# #3890 验证报告：locale 文件相对导入被编译成错误深路径

## 结论

| 项目 | 结果 |
| --- | --- |
| 仓库记录的版本 | `@nuxtjs/i18n@10.2.1` |
| 该版本是否有问题 | 有，100% 复现 |
| 仍存在问题的最后一个版本 | `10.4.1` |
| 修复版本 | **`10.5.0`** |
| 修复提交 | **`c1187ef55a0e3c31fef5935368c6bdfac6262276`** |
| 对应 PR | #4058 `fix: skip optimizing dynamic locale files` |
| 测试时固定不变的 Nuxt 版本 | `4.2.1` |

修复并非来自 Nuxt 升级，也不需要升级 Nuxt；在 Nuxt `4.2.1` 下仅把
`@nuxtjs/i18n` 升到 `10.5.0` 即可解决。

## 复现方式

将 `package.json` 中的依赖固定为：

```json
{
  "dependencies": {
    "@nuxtjs/i18n": "10.2.1",
    "nuxt": "4.2.1"
  }
}
```

然后运行：

```bash
rm -rf .nuxt
pnpm exec nuxt dev
```

启动后访问 `http://localhost:3000/en`：

```text
HTTP 500
Cannot find module '/i18n/locales/en/common.js'
imported from .nuxt/dev/index.mjs
```

同时 `.nuxt/dev/index.mjs` 中出现错误路径（正好是 issue 中描述的 9 层 `../`）：

```js
import common from '../../../../../../../../../i18n/locales/en/common.js';
```

该文件内容为 `i18n/locales/en/index.js`：

```js
import common from './common.js'

export default {
  ...common,
}
```

## 版本二分结果

每个版本都执行：修改依赖版本 → `pnpm install` → 删除 `.nuxt` →
启动 `nuxt dev` → 检查 `.nuxt/dev/index.mjs` 并请求 `/en`。

| 版本 | 结果 |
| --- | --- |
| `10.2.1`（仓库记录版本） | 有问题，`/en` 返回 500 |
| `10.4.0` | 有问题 |
| `10.4.1` | 有问题 |
| `10.5.0` | 正常，`/en` 返回 200，嵌套导入被内联进构建产物 |

`10.4.1` 与 `10.5.0` 之间没有其他正式版本，因此修复版本确定为 **`10.5.0`**。

## 定位到具体提交

在 `nuxt-modules/i18n` 仓库中检查 `v10.4.1..v10.5.0` 的提交：

```bash
git log --oneline v10.4.1..v10.5.0
```

关键提交：

```text
c1187ef fix: skip optimizing dynamic locale files (#4058)
```

`src/transform/resource.ts` 中的 `ResourcePlugin.resolveId` 发生如下变化：

```diff
 resolveId(id) {
-  if (!id || id.startsWith(VIRTUAL_PREFIX_HEX) || !id.startsWith(NUXT_I18N_VIRTUAL_PREFIX)) {
+  if (!id || id.startsWith(VIRTUAL_PREFIX_HEX)) {
     return
   }

+  // claim i18n file paths so other plugins (e.g. `unplugin-vue-i18n` since vite 8) cannot
+  // resolve these to virtual modules loaded from disk, which would skip our transforms (#4049)
+  if (i18nPathSet.has(id)) {
+    return id
+  }
+
   if (i18nFileHashSet.has(id)) {
     return i18nFileHashSet.get(id)
   }
 },
```

`git log -S "claim i18n file paths"` 也唯一指向该提交，且该提交首次包含在
`v10.5.0` 中。

## 提交级验证

为了排除“只是依赖升级碰巧修好”的可能，对 `10.4.1` 只手工施加上述
`resolveId` 修改（不改 `@intlify/unplugin-vue-i18n` 版本），重新运行：

- `.nuxt/dev/index.mjs` 不再出现深层相对导入；
- 嵌套的 `common.js` 被内联；
- `/en` 正常返回。

因此该问题的直接修复就是 `c1187ef` 中 `ResourcePlugin.resolveId` 对
i18n 文件路径的认领逻辑。

## 根因简述

`10.4.1` 及之前，`ResourcePlugin.resolveId` 只处理带 i18n 虚拟前缀的 ID，
locale 文件及其嵌套导入会继续交给其他插件（Vite 8 起为
`unplugin-vue-i18n`）解析。嵌套文件被当成普通磁盘模块加载后，Vite/Nitro
以错误的基准路径生成了深层 `../` 相对导入。

`c1187ef` 让 `ResourcePlugin` 先认领 `i18nPathSet` 中的真实文件路径，
阻止其他插件把 locale 及其导入文件解析成虚拟模块或原始磁盘模块，从而
保证这些文件经过模块自身的 transform，并最终被正确内联。

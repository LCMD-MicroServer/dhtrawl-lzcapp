# dhtrawl LPK

这个仓库只维护 LazyCat 应用包装层。GitHub Actions 每天检查以下上游仓库：

- [dhtrawl-core](https://github.com/dhtrawl/dhtrawl-core)
- [dhtrawl-web](https://github.com/dhtrawl/dhtrawl-web)

检测到上游提交后，Action 会把两个仓库分别构建成镜像，并使用 `lzc-cli` 将镜像嵌入 LPK。对本仓库的 push、手动触发也会执行同样的打包流程，产物在 Action artifact 中，同时创建或更新 GitHub Release。

本地打包时先准备上游源码：

```sh
git clone --depth 1 https://github.com/dhtrawl/dhtrawl-core.git upstream/core
git clone --depth 1 https://github.com/dhtrawl/dhtrawl-web.git upstream/web
npm install --global @lazycatcloud/lzc-cli
lzc-cli project release -f lzc-build.yml -o dist/dhtrawl.lpk
```

首先非常感谢您对 `TDesign` 的贡献, 在这边整理了几个常见的可能会遇到的问题，可以供您参考

## 提交PR后，CI报错

提交 `PR` 后，没有通过 `CI`，我们不会进入 `code review` 阶段，常见的几个报错如下：

<img width="783" alt="image" src="https://user-images.githubusercontent.com/35833812/191157642-2e8eef59-79cc-4ecd-ace5-cd10e6b00a35.png">

`CI` 未通过的情况，可以点击进入 `CI` 详情，看在哪个阶段出现的报错：

### 单元测试报错

如下图是单元测试报错，从单元测试信息可以看到是因为 `snapshot` 在代码改动后不匹配。

<img width="810" alt="image" src="https://user-images.githubusercontent.com/35833812/191157941-e7f9a803-87ae-4021-92d6-58e911272357.png">

如何解决：我们通过在本地运行 `npm run test:update` 更新`snapshot`，改动后的 `snapshot` 也需要一起提交上来，可以作为 `code review` 的参考。

### Lint failed

<img width="1274" alt="image" src="https://user-images.githubusercontent.com/35833812/191159980-f72d14c6-57b4-4591-a291-8588a3869991.png">

该报错问题来源有两种：
- 来自本地代码规范问题，在本地执行 `npm run lint` 自查
- 来自于一些公共依赖的升级后的不兼容，仓库的管理员会第一时间处理好 `ci` 问题，不会超过 `12` 小时，可以等待仓库管理员修复好后，再 `rebase develop` 或者 `merge develop`。

### Fetching submodules failed

报错如下：

<img width="1127" alt="image" src="https://user-images.githubusercontent.com/35833812/191158430-bd16d7d3-bb2e-48ce-9e22-4163eed7d1d5.png">

因为 `TD` 的每个框架都会依赖于 [tdesign-common](https://github.com/Tencent/tdesign-common)，所以会存在一个 `submodules`, 上图的报错原因是把本地的 `common` 改动提交上来了，但是在远端并没有存在这个 `common ref`。

查看是否存在子仓库的改动：

<img width="591" alt="image" src="https://user-images.githubusercontent.com/35833812/191159268-637cd71b-04bd-4c44-8008-015ca3cc11d6.png">

在提交 `PR` 过程中，如果改动到了 `_common`，则需要走 [tdesign-common](https://github.com/Tencent/tdesign-common) 的 `fork` 贡献流程。将本地的改动提交到远端。

### check spelling failed

<img width="977" alt="image" src="https://user-images.githubusercontent.com/35833812/191160494-52b24b04-9894-41a8-9410-14276eaf2142.png">

单词拼写报错，问题来源有两种：
- 查看报错列表，自查 `PR` 中是否存在报错中的单词拼写问题。忽略关键词配置与忽略文件配置可以写到 [typos-config](https://github.com/Tencent/tdesign-vue-next/blob/develop/.github/workflows/typos-config.toml)
- 来源于 `action` 依赖升级后加入的新规则，可等待仓库管理员处理，

## PR 中有 API 的更改

因为 `TD` 是多个框架共用一套 `API`, 在您更改 `API` 之前，请走 `API` 贡献流程 https://github.com/TDesignOteam/tdesign-api 这或许有些麻烦，但是对于我们的维护工作意义重大。

## PR 中的 ChangeLog

`PR` 中的 `changlog` 是我们发版日志的数据来源，所以尽量描述清楚您本次PR所做的事情，`changelog` 遵循 [Angular提交信息规范](https://zj-git-guide.readthedocs.io/zh_CN/latest/message/Angular%E6%8F%90%E4%BA%A4%E4%BF%A1%E6%81%AF%E8%A7%84%E8%8C%83/)，具体示例如下：

- fix(Compoennt): xxxx ([issue #1598](https://github.com/Tencent/tdesign-vue-next/issues/1598))

- 提交类型为 `build`, `ci`, `fix`, `feat`, `docs`, `pref`, `refactor`, `style`, `test`, `chore` 其中之一
- 作用域：一般为组件名，遵循 `CamleCase` 规范
- 更新日志信息：尽量描述清楚您解决的问题，
- 关联issue：需要加上相关联的 `issue`，具体格式如上
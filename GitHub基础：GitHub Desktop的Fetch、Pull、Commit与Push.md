# GitHub Desktop 基础操作知识点

## 一、四个核心动作

| 操作 | 作用 | 记忆 |
|---|---|---|
| Fetch origin | 检查 GitHub 云端是否有新提交，并更新远端状态 | 查 |
| Pull origin | 把云端的新提交同步到本地 | 取 |
| Commit | 把本地修改记录成一个版本 | 存 |
| Push origin | 把本地提交上传到 GitHub 云端 | 传 |

## 二、正常工作流程

1. 修改并保存本地文件。
2. 在 Summary 中填写简短的提交说明。Summary 是必填项。
3. Description 用来写详细说明，可以留空。
4. 点击 Commit，把修改记录到本地版本库。
5. 点击 Push origin，把本地提交上传到 GitHub。

简化记忆是：修改 → Summary → Commit → Push。

## 三、为什么开始工作前先 Fetch origin

Fetch origin 只检查云端状态，通常不会改动当前本地文件。它可以告诉你云端是否有新的提交。

如果 Fetch 之后出现 Pull origin，说明 GitHub 云端比当前电脑多了提交。此时本地没有未提交修改，可以点击 Pull origin 把云端更新同步下来，再开始工作。

## 四、本地和云端同时有修改时

GitHub Desktop 可能提示无法 Pull，因为云端更新会覆盖本地文件。先保留本地修改，再决定如何处理。可以先 Commit 本地工作，然后 Pull，再解决冲突并 Push。Stash changes and continue 会暂存本地修改，拉取完成后再恢复。

## 五、常见状态

- Changes 2：有两个文件被修改，尚未 Commit。
- No local changes：本地没有未提交修改。
- 1 ↑：有一个本地提交等待 Push。
- 5 ↓：云端有五个提交等待 Pull。
- Push origin：本地有提交可以上传。
- Pull origin：云端有提交可以同步。

## 六、一个完整例子

开始工作前点击 Fetch origin。若出现 Pull origin 且本地没有修改，先 Pull。修改文件后填写 Summary，点击 Commit，再点击 Push origin。确认顶部回到 Fetch origin，且 Changes 清空后，说明本地和云端已经同步。

# 跳一跳

一个可以直接在手机浏览器里玩的「跳一跳」小游戏。纯 HTML + Canvas + JavaScript，没有依赖、不需要构建，音效也是代码合成的。

## 怎么玩

- **按住屏幕蓄力，松手起跳**，按得越久跳得越远。
- 跳到下一个方块上得 1 分；跳歪了就掉下去，游戏结束。
- 落在方块**正中心**有加分，连续踩中依次 +2、+4、+6……最高 +32。
- **音乐盒**方块：跳上去会响一个音。
- **便利店**方块：在上面停留 2 秒（蓄力的时间不算）得 15 分。
- 右上角按钮可以开关声音；电脑上也可以用鼠标或空格键玩。

## 放到 GitHub 上，用网页玩

1. 在 GitHub 新建一个仓库（选 Public）。
2. 把这个文件夹里的文件上传到仓库根目录：`index.html`、`icon.png`、`manifest.json`、`README.md`。
   （网页上点 **Add file → Upload files**，把文件拖进去，再点 **Commit changes**）
3. 进入仓库的 **Settings → Pages**，在 *Build and deployment* 里把 Source 选成 **Deploy from a branch**，Branch 选 **main** 和 **/ (root)**，点 **Save**。
4. 等一分钟左右，页面上会出现网址：`https://你的用户名.github.io/仓库名/`
5. 用 iPhone 的 Safari 打开这个网址就能玩。

如果习惯用命令行：

```bash
git init
git add .
git commit -m "跳一跳"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

推送之后同样在 Settings → Pages 里开启 GitHub Pages。

## 加到 iPhone 主屏幕（像 App 一样全屏）

用 Safari 打开网址 → 点底部的「分享」按钮 → 选「添加到主屏幕」。

## 常见问题

- **没有声音**：iPhone 侧边的静音开关打开时，网页游戏的声音会被系统静音。关掉静音开关，或用音量键调高媒体音量。
- **最高分丢了**：最高分保存在浏览器里，换浏览器、清除网站数据或用无痕模式打开都会丢。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 游戏全部代码（样式和脚本都在里面） |
| `icon.png` | 图标 |
| `manifest.json` | 添加到主屏幕时的配置 |
| `README.md` | 本说明 |

想调难度，改 `index.html` 里的这几个常量就行：`JUMP_SPEED`（蓄力速度）、`TOL`（落点容错）、`spawnNext` 里的方块大小和间距。

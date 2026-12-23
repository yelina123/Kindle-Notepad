# Kindle-Notepad

给 Kindle 墨水屏做的**单文件富文本笔记本**：打开本地 JSON 文档、改完再存回 JSON，支持加粗 / 斜体 / 下划线 / 删除线 / 标题。

- 在线地址（Kindle 10 代可用）：<https://yelina123.github.io/Kindle-Notepad/>
- 全部代码都在 `index.html` 一个文件里，无外链、无构建、无依赖，离线可用。
- 黑白印刷风格，纯点按交互，FOR KINDLE · BY yelina123。

## 怎么用

### 1. 打开

| 设备 | 方式 |
| --- | --- |
| 桌面浏览器 / Kindle 10 代 | 直接访问 <https://yelina123.github.io/Kindle-Notepad/> |
| Kindle 8 代（离线） | 把 `index.html` 拷进 Kindle 的 `documents` 文件夹（USB 连接后可见），用实验性浏览器打开 `file:///mnt/us/documents/index.html`，加到书签 |
| 局域网 | 电脑上 `python3 -m http.server 8000`，Kindle 访问 `http://<电脑IP>:8000/` |

### 2. 写

- 点正文调出键盘输入，回车分段。软键盘弹出时格式栏会固定在屏内原尺寸、只收缩正文区；键盘很矮时自动收起底部按钮，收起键盘后恢复。
- 长按并拖动选中一段文字，再点上方 **B 加粗 / I 斜体 / U 下划线 / S 删除线**，样式可叠加，再点一次取消。
- **H 标题**：把光标所在段切成标题，再点还原成正文；标题里回车自动接正文段。
- 第二行是 **撤销 / 重做 / 清除格式**，底部是 **保存 / 导出 JSON / 上翻 / 下翻**。
- 修改约 1 秒后自动存进浏览器本地（文档库），点标题可重命名。

### 3. 打开本地 JSON

文档库有两个入口：

- **打开 JSON 文件**：系统文件选择器，选 `.json` 或 `.txt` 即可（桌面、新版 Kindle）。
- **按路径打开**：直接填地址读取，适合 Kindle 8 代本地文件或站点内文件：
  - `file:///mnt/us/documents/note.json`
  - `notes/demo.json`（与页面同目录的相对路径；仓库自带 [`notes/demo.json`](notes/demo.json) 可试）

### 4. 保存为 JSON

编辑页底部 **导出 JSON**：

- **下载 .json**：桌面、新版 Kindle 直接得到 `.json`。
- **下载 .txt**：部分 Kindle 固件只允许下载 TXT 类型；文件内容与 `.json` 完全相同，读回时照常识别。
- **查看 JSON 文本**：浏览器连下载都拦截时的兜底，全选后可手动复制。

> 提示：Kindle 8 代用 `file://` 打开时，浏览器本地存储可能只保留本次会话；重要内容请导出文件。

## JSON 格式

```json
{
  "format": "kindle-notepad",
  "version": 1,
  "id": "d1797950655012-651",
  "title": "示例文档",
  "updated": "2026-12-22T14:44:16Z",
  "blocks": [
    { "type": "h2", "runs": [{ "t": "标题" }] },
    {
      "type": "p",
      "runs": [
        { "t": "普通文字，" },
        { "t": "加粗", "b": true },
        { "t": "、", "i": true },
        { "t": "斜体下划线", "i": true, "u": true },
        { "t": "删除线", "s": true }
      ]
    }
  ]
}
```

- `blocks`：段落数组，`type` 可取 `p`、`h2`、`h3`、`h1`、`quote`（`li` 也会保留）。
- `runs`：纯文字片段，`t` 是文字，`b` / `i` / `u` / `s` 是加粗 / 斜体 / 下划线 / 删除线标记（缺省即无样式）。
- 打开时也接受只有 `text`、`content` 或纯字符串数组的简易 JSON，以及 `.txt` 扩展名的同内容文件。

## 已知局限

- 墨水屏上粗体、斜体由系统合成，不同固件字形略有差异；下划线与删除线稳定。
- 普通桌面 Chrome 直接以 `file://` 打开时会禁止页面读取本地文件，此时「按路径打开」会报错，请用「打开 JSON 文件」。
- Kindle 10 代（固件 5.16.4 起）禁用了本地文件协议，只能通过在线地址访问。
- 每次保存整篇序列化，建议单篇控制在 2 万字符以内。

## 开发与验证

实现细节、Kindle 兼容取舍、测试脚本都记在配套知识库 `kindleskills-private` 的 `notepad/` 目录：

```bash
python3 <kindleskills-private>/notepad/scripts/test_notepad.py <Kindle-Notepad/index.html>
```

## License

MIT · yelina123

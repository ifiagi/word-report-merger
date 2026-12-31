# 报告合并助手

简体中文 · [English](#english) · [繁體中文](#繁體中文)

通过页面右上角的语言菜单切换界面和修改清单语言。切换时会保留核对结果，不会翻译报告正文。

把多份基于同一初稿的 Word 报告合成一份 `.docx`。独立修改自动合并，有分歧的地方可以逐项选择，或手动改写单个段落。

## 使用

1. 用新版 Chrome 或 Edge [打开网页](https://ifiagi.github.io/word-report-merger/)。也可以下载仓库后双击 `index.html` 离线使用。
2. 选择一份共同初稿，添加每位成员修改后的**完整报告**。建议用成员姓名区分文件名。
3. 点击「开始对比」，逐项核对冲突、整段删除和结构变化。也可以展开自动合并列表检查结果。
4. 下载汇总稿和修改清单。在 Word 中复核排版、编号、目录、引用和未合并的内容。

## 合并范围

- 支持普通正文段落、同一段中能明确分开的改动，以及结构相同的表格单元格文字。
- 以初稿为排版基础。仅改格式的操作不会合并。图片、公式、超链接、批注、页眉页脚、脚注等复杂内容请在原稿和成员稿中单独核对。
- 请使用未加密的 `.docx`。若有未处理的修订，请先在文件副本中接受或拒绝修订。
- 一次最多添加 30 份成员稿，所有文件合计不超过 250 MB。

## 隐私

文件由浏览器在本机处理。工具不上传报告，不依赖外部脚本。关闭页面前请下载需要保存的结果。请勿将报告、成员稿和修改清单提交到公开仓库。

## English

[Open Report Merger](https://ifiagi.github.io/word-report-merger/) in a recent version of Chrome or Edge. For offline use, download the repository and open `index.html`. Select **English** in the top-right menu. Switching languages keeps your files and review decisions in place. It does not translate the report.

1. Choose one original Word report and a complete copy revised by each team member. Use distinct filenames to identify the authors.
2. Select **Compare**. The tool compares each revision with the original, merges independent changes and flags conflicts and whole-paragraph deletions for review.
3. Choose which version to keep or edit a paragraph manually. Expand the automatic merges to check them.
4. Download the merged report and change log before closing the page. Review layout, numbering, references and the table of contents in Word.

The tool processes files on your device without uploading them. Use unencrypted `.docx` files, up to 30 revisions and 250 MB in total. Accept or reject tracked changes in a copy first. The tool merges body text and text in tables with unchanged structure. Check formatting, images, equations, links, comments, headers, footers and footnotes separately.

## 繁體中文

使用新版 Chrome 或 Edge [開啟報告合併助手](https://ifiagi.github.io/word-report-merger/)，或下載專案後開啟 `index.html` 離線使用。從右上角選擇「繁體中文」。切換語言會保留已選檔案及核對結果，不會翻譯報告內文。

1. 選取一份共同初稿，以及每位成員修改後的完整報告。建議用成員姓名區分檔名。
2. 按「開始比對」。工具會將每份成員稿與初稿比對，自動合併獨立修改，並列出衝突及整段刪除的地方。
3. 選擇要保留的版本或手動改寫段落。也可展開自動合併清單逐項核對。
4. 關閉網頁前請下載合併稿和修改清單，並在 Word 中檢查排版、編號、引用與目錄。

檔案只在本機處理，不會上傳。請使用未加密的 `.docx` 檔案，一次最多加入 30 份成員稿，所有檔案合計不得超過 250 MB。若有未處理的修訂，請先在副本中接受或拒絕。工具支援內文和結構不變的表格文字，請另外核對格式、圖片、公式、連結、註解、頁首、頁尾和註腳。

# LongPrint | 长图分页打印

将长截图、图片和 Safari 整页截图生成的长 PDF 自动分页为 A4。一个独立的 HTML 文件，下载后可离线使用，不需要安装 Python、服务器或浏览器扩展。

## 下载与使用

1. [下载 LongPrint.html](https://github.com/jetorz/LongPrint/raw/refs/heads/main/LongPrint.html)。如果浏览器显示源代码，请使用 GitHub 文件页的 Download raw file，或另存为 `LongPrint.html`。
2. 在桌面浏览器中双击打开 HTML，选择或拖入 PNG、JPG、WebP、PDF 文件。
3. 设置每张 A4 的分块数（1、2、4、8）及页边距，使用默认智能分页。
4. 核对预览后，点击打印，在系统打印对话框中选择打印机或保存为 PDF。

## 功能特点

- 智能检测文字行，尽量在行间空隙中间分页；图片区域可以切分，避免不必要的空白。
- PDF 仅作为打印输入，在浏览器中转为图像，不提供 PDF 编辑或原生矢量重排。
- 文件在本机浏览器内处理，无联网依赖，不上传服务器；PDF.js 资源已内嵌。
- 保留固定分页和可选人工调整，复杂图文应核对预览。

## 支持范围

当前已在 Chromium 浏览器完成图片、中文长 PDF、混合文件及四种 A4 布局的离线打印测试。极长或超出浏览器画布、像素及页数限制的文件会明确拒绝导入，而不是静默截断；此时请分批处理。密码保护的 PDF 请先解密。尚未完成真实 iOS Safari 浏览器全量测试。

## 第三方组件

内置 Mozilla [PDF.js](https://github.com/mozilla/pdf.js) 5.6.205 及所需资源。其原始许可证与第三方声明见 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)，也已嵌入 HTML。仅需下载 HTML 即可运行。

## 许可证 | License

LongPrint 的原创代码与项目文档采用 [MIT License](LICENSE)。允许使用、修改、再发布及商用，但需保留版权及许可证声明。内嵌 PDF.js 及其他第三方资源仍分别适用其原始许可，详见 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)；再发布时须保留相应声明。

LongPrint's original code and project documentation are licensed under the MIT License. Bundled third-party resources retain their respective licenses; see [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## English overview

LongPrint is a self-contained, offline browser utility for printing long screenshots and PDF pages onto A4 paper. It detects text rows and prefers cuts in the gaps, while allowing pictures to span page boundaries. Download the HTML, open it locally, import files, and print or save as PDF.


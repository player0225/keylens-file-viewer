# KeyLens · 密钥库与文件查看器

单文件、离线运行的本地文件查看器。所有解析都在浏览器内存中完成，不上传文件、不发起网络请求。

直接双击 `index.html` 即可使用，也可用任意静态服务器托管。

## 功能

- **密钥库**：JKS / JCEKS / PKCS#12 自动识别；查看、编辑、导入导出、保存；CMS（PKCS#7）签名与验签。
- **程序与系统**：PE/COFF（EXE/DLL/SYS/OCX/SCR/COM）、MSI/MSP、CAB、LNK、Prefetch；PE 节区、导入导出、签名证书。
- **磁盘与镜像**：FAT12/16/32、exFAT 目录浏览；ISO 9660/Joliet 子目录浏览；NTFS/ReFS 引导参数；MBR/GPT 分区表；WIM/ESD 头与 XML 元数据。
- **文档与数据**：DOCX/XLSX/PPTX 及宏模板提取；旧版 DOC/XLS/PPT/VSD/PUB 与 ACCDB 读取 OLE 元数据；SQLite Schema。
- **归档**：ZIP/JAR/WAR/EAR/AAR/APK 条目浏览与解压；TAR 提取；GZIP 解压；BZIP2/7z/RAR/CAB/WIM/ESD 识别与清单。
- **媒体与图片**：PNG/JPEG/GIF/BMP/ICO/WEBP/SVG 预览；WAV/MP3/FLAC/AIFF/OGG/M4A/MP4/WEBM 等浏览器可解码格式播放；TIFF/HEIC 元数据。
- **代码与配置**：Java Class、PYC、HPROF、JImage、VBE；JSON/XML/YAML/TOML/properties/.env/脚本/SQL 高亮；任意文件十六进制与字符串提取。

## 界面与性能

- 大文本首屏渐进渲染 800 行，按需加载后续内容。
- 文本筛选 200 ms 防抖，只刷新文本区，不重建页面。
- 侧栏文件搜索；报告分为「概览 / 字符串 / 十六进制」三标签。
- ISO、FAT/exFAT 目录支持进入子目录与返回上级。

## 限制

- 旧版 Office 仅读取 OLE 目录与属性，不还原正文。
- NTFS/ReFS 仅显示引导扇区参数，不浏览文件。
- 7z/RAR/CAB/WIM/ESD 不解压；BZIP2 仅识别头。
- WMA/WMV 等浏览器不支持的编码无法播放。
- 单文件大于 300 MB 会跳过。

## 隐私

文件内容、口令与密钥只存在于当前页面内存。关闭页面即清除；代码不包含任何上传或远程请求逻辑。

## 许可

未附带开源许可证。未经作者许可，请勿用于商业分发。

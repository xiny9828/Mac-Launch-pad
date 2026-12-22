# Mac-Launch-pad

macOS 启动台定制版本，包含原生设置窗口、定制关于页面、布局功能和安装包。

## 产品效果

<img width="6000" height="4500" alt="Image0001-tuya" src="https://github.com/user-attachments/assets/dde4eac3-cb9d-4896-ba06-0a39728778e3" />
<img width="6000" height="4500" alt="2-tuya" src="https://github.com/user-attachments/assets/0b20f4b7-7afe-45b2-9a17-829873eab68f" />



## 发布文件

- **启动台安装包.dmg**：macOS 安装包
- **启动台源码.zip**：源代码、构建脚本和验收工具
- **SHA256SUMS**：发布文件的 SHA-256 校验值

[下载最新发行版](https://github.com/xiny9828/Mac-Launch-pad/releases/latest)

## 安装

1. 下载「启动台安装包.dmg」。
2. 打开磁盘映像，将「启动台.app」拖入「应用程序」文件夹。
3. 首次打开时按 macOS 的提示完成授权。

## 继续开发

解压「启动台源码.zip」后，在 Apple Silicon Mac 上进入源码目录。使用现有启动台应用作为底包，并把输出写入新的路径：

```sh
python3 build.py "/path/to/启动台.app" "work/next/启动台.app"
```

源码中的 `src/` 目录包含设置窗口、关于页面和兼容层实现，`qa/` 目录包含离线验收工具。

## 检查更新

检查更新读取 GitHub 公开发行页并解析最新标签。这样不会受到 GitHub REST API 按出口 IP 计算的公共限额影响，也不会自动替换应用。

当前交付版本为 1.0.1。安装包使用本机临时签名，未进行 Apple 公证。发布文件可使用 `SHA256SUMS` 进行完整性校验。

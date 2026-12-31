# Hexcal firmware

Firmware for Hexcal devices, released between versions of the [Hexcal app](https://github.com/hexcal-official/hexcal-app-releases).

You don't need to download anything here. The Hexcal app looks for new firmware when it starts and once a day, shows it on the device's page, and installs it when you choose to update. What changed in each version is on the [Releases page](https://github.com/hexcal-official/hexcal-firmware-releases/releases).

## What a release holds

- one image for each part that has firmware: `bridge` and `lamp_app` (Hexcal Studio), `studio_esp32` (Hexcal Studio Smart), `rgb` (Hexcal RGB)
- `firmware-list.json`: each image's version, size, SHA-256 and the oldest Hexcal app that can install it
- `firmware-list.json.sig`: Hexcal's signature over that list

The app accepts a list only with a valid Hexcal signature, and an image only if it matches the list. The device then checks the image's own signature before it uses it. Installing an image any other way is not supported.

This repository holds release files only, no source code.

---

# Hexcal 固件

Hexcal 设备的固件，在 [Hexcal App](https://github.com/hexcal-official/hexcal-app-releases) 的两个版本之间也可以单独发布。

这里的文件不需要自己下载。Hexcal App 在启动时和每天一次检查新固件，显示在设备页面上，由你选择更新时再安装。每个版本改了什么，见 [Releases 页面](https://github.com/hexcal-official/hexcal-firmware-releases/releases)。

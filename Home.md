### 筆記
BIOS -> Legacy BIOS, UEFI BIOS
BootLoader -> Grub(單階段啟動), Uboot(兩階段啟動，嵌入式專用)

BIOS將Boot Loader(原本MBR內)載入到記憶體(RAM)後，並將控制權給 Boot Loader
Boot Loader 準備把 Kernel image 從硬碟讀到記憶體中，接者跳轉到Kernel的入口點執行，開始啟動作業系統

OVMF(Open Virtual Machine Firmware)，提供QEMU拿來做為虛擬機的UEFI BIOS

### 文件
[鳥哥 - 第十九章、開機流程、模組管理與 Loader](http://linux.vbird.org/linux_basic/0510osloader.php) \
*[Writing a Bootloader Part 1](http://3zanders.co.uk/2017/10/13/writing-a-bootloader/) \
[osdev](https://wiki.osdev.org/Main_Page)
### 參考影片
[nanobyte](https://www.youtube.com/channel/UCSPIuWADJIMIf9Erf--XAsA/videos) \
[Ed Nutting](https://www.youtube.com/playlist?list=PLKbvCgwMcH7BX6Z8Bk1EuFwDa0WGkMnrz) \
[Poncho](https://www.youtube.com/channel/UC15iQ_QzTPxB6yGzzifJfKA/playlists) \
[CodePulse](https://www.youtube.com/watch?v=FkrpUaGThTQ&list=PLZQftyCk7_SeZRitx5MjBKzTtvk0pHMtp) \
[Nick Blundell](https://www.youtube.com/user/blundelnyt/videos)

### todo
使用 UEFI \
使用 Grub

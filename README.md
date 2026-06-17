
涮固件factory 后涮入

cd /tmp
# 重新下载AX5JDC专用1G CDT
wget https://raw.githubusercontent.com/as886944123/AX5JDC-1G-CDT/refs/heads/main/cdt-xiaomi_AX1800_1G.bin
# 校验MD5确认文件完好
md5sum /tmp/cdt-xiaomi_AX1800_1G.bin
# 正确写入双CDT分区
dd if=/tmp/cdt-xiaomi_AX1800_1G.bin of=/dev/mmcblk0p10
dd if=/tmp/cdt-xiaomi_AX1800_1G.bin of=/dev/mmcblk0p11
sync
reboot

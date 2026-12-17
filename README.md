# IntelAllBluetooth
基于MT7922BLT的intel全系列蓝牙驱动，仿冒BCM

蓝牙总览：https://github.com/angus666888/Bluetooth-guide.git

AX211，AX210实测加载成功

其余卡未经测试，基于MT7922开发，适配全系列intel网卡，可以提交log

{
  echo "=== SYSTEM & KEXTS ==="
  sw_vers
  kmutil showloaded 2>/dev/null | grep -iE "Intel|Bluetooth|Brcm|BlueTool|Lilu" || kextstat | grep -iE "Intel|Bluetooth|Brcm|BlueTool|Lilu"
  echo "=== IOREG USB & INTELALLBLUETOOTH ==="
  ioreg -r -c IOUSBHostDevice -l | grep -E "idVendor|idProduct|USB Product Name|IntelAllBluetooth|VersionInfo|HCIPatchStatus|FirmwareStatus|FirmwareLoaded"
  echo "=== KERNEL LOG ==="
  log show --last 15m --style compact --predicate 'process == "kernel" AND (eventMessage CONTAINS "angus.IntelAllBluetooth" OR eventMessage CONTAINS "IntelAllBluetooth")'
  echo "=== BLUETOOTHD LOG ==="
  log show --last 5m --style compact --predicate 'process == "bluetoothd" AND (eventMessage CONTAINS[c] "bcm" OR eventMessage CONTAINS[c] "vsc" OR eventMessage CONTAINS[c] "error" OR eventMessage CONTAINS[c] "fail" OR eventMessage CONTAINS[c] "init")' | tail -n 80
} > ~/Desktop/intel-bt-diag.txt

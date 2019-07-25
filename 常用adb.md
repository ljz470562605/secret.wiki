常用功能
获取包名  adb shell pm list package

 
电池信息
获取手机电池信息  
adb 命令： adb shell dumpsys battery
信息：
  AC powered: false
  USB powered: true
  Wireless powered: false
  Max charging current: 0  
  status: 1 //电池状态，2：充电状态 ，其他数字为非充电状态 
  health: 2
  present: true
  level: 80 //电量：百分比
  scale: 100
  voltage: 4331 //表示目前電池電壓
  temperature: 255 //电池温度
  technology: Li-ion //表示電池的種類，最常見的就是 Li-ion 鋰電池。
改变手机电池状态
adb命令： 切换手机电池为非充电状态：adb shell dumpsys battery set status 3 
# 家庭 Wi-Fi 晚上变慢：区分无线、接入与目标服务

晚上网页慢、会议掉线或视频缓冲时，先用一次短对照判断问题在哪里。排查时固定设备与一个可访问的目标，每次只切换接入方式或时段。

1. 同一时段对比路由器旁的 Wi-Fi 和有线连接。仅 Wi-Fi 偏慢时，检查距离、频段、信号和同频拥堵。
2. 两种接入都慢时，用手机移动网络对同一目标做短对照，并用另一个目标交叉复测。记下是否伴随云备份或大文件上传。
3. 仅代理路径变慢时，在客户端日志核对出口。用同一目标分别测试日间和晚高峰，记下失败次数和首字节时间。
4. 只有一个站点出错时，核对服务状态、权限和应用报错，再决定是否调整家庭网络。

可用[延迟与失败率记录方法](https://github.com/miamia0824/Clash-VLESS-Node-Troubleshooting-Guide/blob/main/docs/latency-testing.md)保存对照结果，或从[客户端症状索引](https://github.com/miamia0824/Clash-VLESS-Node-Troubleshooting-Guide)继续。

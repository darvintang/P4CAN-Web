# P4CAN-Web

`App.html` 保留旧 App 使用的已发布页面，不再由新版生成或发布脚本覆盖。`App-v2.html` 为通用 BLE 业务桥配套入口，新 App 仅从此地址检查更新；两个入口分别维护。

公开的 P4CAN App Web 资源。`Edition.html` 为离线预览，使用模拟数据，不连接设备。文件名用于识别 Edition，请勿更名。

在 P43CAN 根目录运行 `python3 -B build/preview_dashboard.py` 和 `python3 -B build/test_preview.py`，检查预览后将 `preview/Edition.html` 同步到这里。仅提交可公开的页面资源，不包含 App 源码、凭据或设备数据。

`App-v2.html` 是随 iOS 打包的业务页，通过原生蓝牙桥访问真实设备，不包含模拟数据。首页车速、挡位和功率由 `homeNotify` 订阅、`p4Realtime` 接收，首页综合状态、控制器、设置状态和遥控事件由 `p4Status` 接收。需配套 App 和固件，不回退到轮询。设备网页使用 WebSocket 接收相同的精简状态，保留 HTTP 回退。修改 `Edition/dashboard_source.html`、`Universal/zh-CN/dashboard_source.zh-CN.html` 中的热管理回路或 `build/app_*.js` 后，在 P43CAN 根目录运行 `python3 -B build/app_dashboard.py` 重新生成。不要用预览文件覆盖它。

更多功能页通过 `groups=more-config` 一次读取五项配置，进入页面或配置回读时重新获取。设备 Web 周期刷新时复用 10 秒内的配置；车门控制收起使用 `moreLite`，展开使用 `more`，座椅展开时追加 `L` 或 `R`。App 按展开状态读取对应 BLE 接口，不缓存开门或座椅可用性。

电池详情使用 `view=battery`，电芯数组首次非空后每 5 秒更新，App 热管理回路使用 `view=thermal`。抓包最近 100 帧使用 `cursor=first` 初始化，之后回传响应中的 `cursor`，遇 `reset` 替换窗口。WebSocket 和蓝牙共用紧凑行 `[time,bus,txStatus,id,mux,dlc,data,txReason]`，`txStatus=null` 表示 RX。CSV 导出不受影响。


`web-version` 自动跟随 iOS `MARKETING_VERSION`，纯页面更新通过 `web-build` 和 `ui-version` 区分；涉及原生桥或固件接口变更时仍需配套升级。

`web-build` 为页面生成时的 Unix 秒数，签名头沿用此值。重复生成相同内容不改变构建时间或已有签名。

在 P43CAN 根目录执行 `./bin/publish_app_html.sh` 本地生成、测试、签名和验签。追加 `--publish` 才会提交并推送 `App-v2.html` 到 `main`。不要编辑签名后的文件。发布私钥仅留在发布机，不上传。

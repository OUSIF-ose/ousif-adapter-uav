# ousif-adapter-uav

> OUSIF 无人机适配器：多旋翼 / 固定翼 / 自动机场接入。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/calvinusys
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 设备适配器（无人机 / 自动机场） |
| 责任 SIG | Adapter SIG |
| 许可 | Apache-2.0 |
| 站点场景 | S1 城市巡防（含机场联动）、S2 物流配送 |

## 与站点适配器目录的对应

- 通用通道 `ousif-http`、`ousif-ws`、`mqtt5` 已标记「可运行」，可作为设备代理与边缘网关的接入基线。
- `dji-cloud` 标记为「待共建 / 待联调」：需取得厂商接口、型号与固件版本；当前不声明设备兼容性。
- 站点 S1 使用 `patrol.start` / `inspection.start`，S2 使用 `delivery.start`；指令必须带有效期、状态版本与控制租约，执行回执分受理与结果两步。

## 协议口径（V1.0 草案）

物模型三要素（属性/事件/服务）、能力分级 L1–L5（V1.0 到 L4，L5 保留等级号）、六级 Topic 七通道（遥测/指令/事件/请求/状态/实时遥控）、18 位设备编码（2+4+12，厂商 SN 作别名映射）。

## 成熟度与边界

站点联调环境不宣称完成全体系认证或万级设备生产验收。自动机场联动、编队飞行、载客等高风险能力首期不开放；真实设备须完成接口、固件、能力及安全验证证据登记。

## 参与共建

CLA/DCO 双轨；共建任务与工具包见 https://152.136.39.242/ousif/#adapters 和 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

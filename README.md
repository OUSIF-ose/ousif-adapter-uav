# ousif-adapter-uav

> OUSIF 无人机适配器（规划中，暂无代码）：多旋翼、固定翼无人机与自动机场接入。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 状态

**规划中，暂无代码。** 本仓库目前只有说明文件和许可证，没有可运行的适配器实现，也不声明任何厂商、型号或固件的兼容性。

## 规划方向

- 把多旋翼、固定翼无人机和自动机场的厂商协议映射到 OUSIF 统一消息契约。
- 目标场景：S1 城市治理及治安巡逻、S2 物流综合配送。
- 首期不开放自动机场联动、编队飞行、载客等高风险能力。

## 当前相关实现

- [ousif-adapter-dji](https://github.com/OUSIF-ose/ousif-adapter-dji)：DJI Cloud 只读映射演示。
- [ousif-connector-core](https://github.com/OUSIF-ose/ousif-connector-core)：连接器中台工程初稿。
- [ousif-protocol-spec](https://github.com/OUSIF-ose/ousif-protocol-spec)：机器可读契约。

## 参与共建

本仓库暂不接收 Issue 和 PR。需求、建议或认领开发，请到 [ousif-connector-core 的 Issues](https://github.com/OUSIF-ose/ousif-connector-core/issues) 提出，流程见[贡献指南](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md)。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Status:** planned. This repository contains only this README and the license. There is no adapter implementation yet, and no vendor, model or firmware compatibility is claimed.

**Planned scope:** map vendor protocols for multi-rotor and fixed-wing UAVs and automated docks to the OUSIF message contracts, for S1 urban governance and public-security patrol and S2 integrated logistics delivery. Automated dock coordination, formation flight and passenger carrying are not opened in the first phase.

**Related implementation today:** [ousif-adapter-dji](https://github.com/OUSIF-ose/ousif-adapter-dji) (DJI Cloud read-only mapping demo), [ousif-connector-core](https://github.com/OUSIF-ose/ousif-connector-core) (connector engineering draft) and [ousif-protocol-spec](https://github.com/OUSIF-ose/ousif-protocol-spec) (machine-readable contracts).

**Contributing:** this repository does not take issues or pull requests for now. To propose or pick up work, open an issue in [ousif-connector-core](https://github.com/OUSIF-ose/ousif-connector-core/issues); see [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md).

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).

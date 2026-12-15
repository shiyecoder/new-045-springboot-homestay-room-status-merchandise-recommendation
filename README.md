# 基于SpringBoot+Vue的民宿房态与周边玩乐推荐系统

**项目编号** `NEW-045`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-045，基于SpringBoot+Vue的民宿房态与周边玩乐推荐系统」。具体材料以回复为准。

## 项目简介

统一房态日历防超售，支持多平台库存同步，把周边玩乐（采摘、徒步、手作）打包成套餐，客人下单时可加购，民宿按核销分成。

民宿老板用 Excel 记房态，多个平台同时卖房容易超售。客人问「附近有什么好玩的」，老板只能凭记忆推荐，转化不了二次消费。

#### 适用角色

- **住客**　查房态、预订、加购玩乐套餐。
- **民宿老板**　房型与房态、订单、套餐配置。
- **周边商家**　维护玩乐项目、核销、结算。

#### 核心功能

**房态管理**

- **日历维护**　按日设置价格与库存。
- **多渠道同步**　各平台库存实时扣减。

**预订**

- **房态查询**　按日期展示剩余房量。
- **加购玩乐**　下单时推荐周边项目。

#### 业务流程与规则

**核心业务流程**

民宿维护房型、房价日历与库存。住客选日期查房态，下单支付。订单同步扣减各平台库存，防止超售。住客可在订单中加购周边玩乐套餐。到店入住，玩乐项目由商家核销。

**关键业务规则**

同一房型同一日期库存不可为负，下单前需校验。取消订单需在入住前 3 天，之后扣首晚房费。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **房型**　相关记录包括房型名、可住人数、床型、基础价、房间数。
- **房态日历**　相关记录包括房型、日期、当日价、剩余房量、是否关房。
- **订单**　相关记录包括订单号、房型、住客、电话、入住、退房、金额。
- **周边玩乐**　相关记录包括项目名、商家、价格、时长分钟、距民宿 km、介绍。
- **玩乐订单**　相关记录包括关联住宿单、玩乐项目、人数、金额、核销码、待使用、已核销、已退款。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用房型、房态日历、订单定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-045/10.jpg)

### 功能要点

- 房态管理

- 预订

- 玩乐与结算

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-045」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

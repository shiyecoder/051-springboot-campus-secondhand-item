# 校园二手物品交易平台

**项目编号** `051`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 051，校园二手物品交易平台」。具体材料以回复为准。

## 项目简介

群消息无法按分类、校区、价格检索，商品曝光完全靠刷屏。

放鸽子、货不对板没有记录，纠纷无法追溯责任。

校外人员混入校园交易，出问题后找不到真实账号。

#### 适用角色

- **学生卖家**　发布闲置、回复咨询、确认面交、下架商品、查看信用分。
- **校园运营人员**　审核商品、维护分类与面交点、受理举报、调整信用分。
- 角色权限按“菜单权限 + 按钮权限 + 数据范围”三层控制：普通用户在门户只看到与本人相关的数据。
- 业务人员按本人或本部门范围查看，管理员按授权组织范围查看。前端隐藏按钮不等于授权，所有写接口必须后端复核。

#### 核心功能

**闲置发布与审核**

提交后进入待审核，运营按违禁品、虚假描述、图片合规三项检查，驳回必须选择原因并填写不少于5字的说明。卖家可编辑后重新提交，审核期间不可被下单。在售商品可手动下架，已售出商品不可再修改价格。同一卖家24小时内最多发布10件，标题与描述重复度超过80%时提示重复发布并转人工复核。

卖家在12小时内确认接单，超时订单自动取消并释放商品。买家可主动取消，取消次数计入信用。

业务字典（状态、类型、级别）写入 sys_dict_type 与 sys_dict_data，页面下拉统一从字典接口取。

**创新点设计：商品定价参考与成交概率评分**

- 根据同分类历史成交价、成色系数、同校在售数量和卖家信用，给出建议价区间与成交概率等级，帮助卖家合理定价、买家判断是否虚高。
- **计算规则**　建议价 = 同分类成交价中位数 × 成色系数 × 校区供需系数。成交概率分 = Σ(单项归一化得分 × 权重)，权重合计100。
- 后台提供规则配置页，权重合计必须等于 100%，修改后记录版本号和生效时间，历史计算不受影响。

**统计看板**

- **看板规则**　默认展示最近 30 天，可切换本月、本季度、本年和自定义日期。筛选条件刷新后保持。
- 图表点击后跳转到带对应筛选条件的列表，统计总数必须与明细总数一致。首页按 1440×900 一屏设计，不出现横向滚动。

校园清新绿风格，门户轻量、卡片化，后台沿用同一主色的管理台布局，不使用大面积渐变和插画。

状态不能只靠颜色表达，必须同时显示中文标签或图标。图表颜色从主色、辅助色、强调色和中性灰派生，同一含义跨页面保持一致。

#### 业务流程与规则

**业务流程与状态机**

- **主流程**　待卖家确认→待面交→已完成。待卖家确认→已取消。待面交→纠纷中→已完成或已取消。
- 状态流转统一由后端 transition 服务校验：先判断当前状态是否允许目标状态，再校验操作人、数据范围和必填原因。
- 最后在同一事务内更新业务表、写状态流水和站内消息。禁止前端直接提交 status 字段绕过流转。

#### 系统设计

**技术选型与运行环境**

- **数据库**　MySQL 8.0，库名 new_051，字符集 utf8mb4，排序规则 utf8mb4_general_ci。
- **文件存储**　本地磁盘 uploads/ 目录，按业务类型分目录，数据库只存相对路径。
- **构建**　Maven 3.9 构建后端，npm 构建前端。JDK 必须为 17。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/051/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 051」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

# [支持多约束和避障功能的城市路口生成完整需求]原始需求
```text
【支持多约束和避障功能的城市路口生成完整需求】
1.输出数据：
  (1)路口外不同方向的进入和退出车道组,按右侧通行规则针对某方向上驶入路口组(进入组)会分布在驶离路口组(退出组)的右侧，每个组由多条从内(左侧)到外(右侧)有序车道组成(以组通行方向为准)，每条车道会引用左右车道边线
  (2)路口连通转向信息：每条关系由一条进入车道、一条退出车道和转向类型(左调头、左转、直行、右转、右调头)组成；进入车道与退出车道在路口会形成1:1、1:N、N:1的连通关系(可理解成一条进入车道会通过左转、直行、右转等组合到达多条不同的退出车道，同理一条退出车道可能会连接来自左转、直行、右转等不同转向类型的进入车道);[同条进入的所有生成曲线和同条退出生成的所有生成曲线除端点外不能有相交(除部分场景外)，需做“同簇非相交约束”处理]
  (3)路口内会分布0个、1个或N个静态多边形形障碍物;[生成曲线不能穿越，需做“避障”处理]
  (4)路口相关的道路边缘线、隔离带边线、绿化带边线等边界线集合;[生成曲线与之不能相交，需做“边界非相交约束”处理]
  (5)粗略路口面;[不能超出面范围，需做“围栏非超出约束”处理]
  (6)路口相关停止线、人性横道
2.连通关系曲线生成需求：曲线生成时需同时考虑“同簇非交约束”“避障”“边界非交约束”“围栏非交约束”等条件的相互制约影响进行综合处理而非单独实现。
  (1)生成曲线端点必须G1连续：每条连通关系生成一条路口内平滑的曲线，曲线端点要与进入和退出连接点位置完全吻合且保持G1连续
  (2)多约束控制：处理各种约束控制需要相互协调并同时考虑避障的相互制约
     a.同簇非相交约束(端点相交除外)：根据路口车道连接关系生成的所有路口内车道曲线，同一进入(或退出)车道连接的所有路口内曲线集合(同簇曲线)除了首尾端点外不能有任何相交(除部分特殊车道a1、a2允许相交外)，可以优先直行为基准向左右两侧排布处理。
       a1.因特定连接关系导致的必须与其他关系跨线的车道(多左转或多右转连接导致的交叉，非内外侧的中间调头车道会与左侧和右侧其他车道交叉)；
       a2.因避障导致的不得不与其他车道相交的除外(逻辑上除真实避障范围外的其他位置逻辑上也不能有相交)；
     b.边界非相交约束：生成的曲线不能与任何边界存在相交
     c.围栏非超出约束：生成的曲线必须完全包含在路口面范围内不能超出面边界
  (3)避障处理：生成的曲线绝不允许穿过障碍物必须避开或绕开，避障处理同时需综合协调“多约束控制”的相互制约;
3.车道边线曲线生成需求：
  (1)根据车道连通关系和车道左右边线可以推出进入和退出的车道线连接关系，需要生成平滑的曲线(同时也要支持"端点G1连续""非相交约束""局部避障"功能)；
  (2)可按同一进入组和同一退出组进行逐个转向组处理，一个转向组生成的路口内相邻两条车道的车道边线需要根据进入侧(和退出侧)相邻两车到的车道边线是否共线决定是生成一条共享车道边线还是各自生成一条车道边线；
  (3)共享车道边线生成可以根据相邻车道进行采样中间线作为共享边线最初形态，然后需要在首尾连接位置进行拟合处理保证曲线平滑且端点G1连续；
4.精细路口面生成需求：根据道路边缘线形态和生成路口线的端点围城的面
5.技术栈:C++/CMake，文件结构不要太过琐碎，不要使用大型开源库(CGAL,Boost等)，可以使用eigen，nlohmann::json, shapelib，geos，Clipper2等微小型开源库
根据需求综合考虑给出选型方案并分析有缺点给出最终选型，尤其针对曲线生成的方案设计时同时满足“多约束控制”和“避障”相会互制约如何实现
```

# 城市路口生成系统详细设计文档

> 版本：1.0  
> 技术栈：C++17 / CMake  
> 适用场景：高精地图路口内车道曲线自动生成，支持多约束协同与障碍物规避

---

## 目录

1. [系统概述](#1-系统概述)
2. [需求分析](#2-需求分析)
3. [技术选型](#3-技术选型)
4. [系统架构](#4-系统架构)
5. [数据模型设计](#5-数据模型设计)
6. [核心算法设计](#6-核心算法设计)
7. [无解场景检测与处理](#7-无解场景检测与处理)
8. [曲线形态质量保障](#8-曲线形态质量保障)
9. [工程健壮性设计](#9-工程健壮性设计)
10. [性能设计](#10-性能设计)
11. [项目文件结构](#11-项目文件结构)
12. [关键参数参考](#12-关键参数参考)

---

## 1. 系统概述

### 1.1 系统目标

本系统以路口外各方向的进入/退出车道组、障碍物、路口边界等结构化数据为输入，自动生成路口内：

- **连通关系曲线**：每条连通关系（进入车道 → 退出车道）对应一条路口内平滑曲线，满足 G1 连续、多约束协同、避障等要求；
- **车道边线曲线**：根据车道连通关系和左右边线推导出的路口内边线，支持共享边线生成；
- **精细路口面**：由道路边缘线形态与连通曲线端点围合而成的精确路口多边形。

### 1.2 核心难点

| 难点 | 描述 |
|------|------|
| 多约束协同 | 同簇非交、边界非交、围栏不超出等约束相互耦合，不能独立处理 |
| 避障与非交的拮抗 | 绕障行为本身可能迫使曲线与相邻同簇曲线交叉，需统一框架协调 |
| 曲线形态质量 | 避障后易出现鼓肚子、折角、局部震荡，需结构性手段修复 |
| 无解场景兜底 | 存在真正几何不可解的情形，必须分类识别并有序降级而非无限优化 |
| 跨方向全局协调 | 不同进入方向的曲线相互感知不足，独立优化可导致跨方向交叉 |

---

## 2. 需求分析

### 2.1 输出数据需求

#### 2.1.1 车道组与车道

- 路口外各方向分为**进入车道组**与**退出车道组**，按右侧通行规则，进入组位于退出组右侧（以通行方向为准）；
- 每组由多条从内（左侧）到外（右侧）有序排列的车道组成；
- 每条车道引用其左右两条**车道边线**。

#### 2.1.2 连通关系

- 每条关系由「进入车道 + 退出车道 + 转向类型」组成；
- 转向类型：左调头、左转、直行、右转、右调头；
- 连通关系支持 1:1、1:N、N:1 三种形态（一进多出、多进一出）；
- 每条连通关系在路口内对应一条生成曲线。

#### 2.1.3 障碍物

- 路口内分布 0 个或多个**静态多边形障碍物**；
- 生成曲线绝对不允许穿越障碍物。

#### 2.1.4 边界线

- 包括道路边缘线、隔离带边线、绿化带边线等；
- 生成曲线与边界线不能有任何相交。

#### 2.1.5 路口面

- **粗略路口面**：输入数据提供，曲线不能超出其范围；
- **精细路口面**：由道路边缘线与连通曲线端点围合生成。

#### 2.1.6 其他要素

- 停止线、人行横道（与曲线端点切线方向有约束关系）。

### 2.2 连通关系曲线生成需求

#### 2.2.1 G1 连续性

- 曲线两端必须与进入/退出连接点位置完全吻合；
- 曲线在端点处的切线方向必须与进入/退出车道方向保持 G1 连续（切线方向一致，不要求曲率连续）。

#### 2.2.2 约束体系（须同时满足，协同处理）

| 约束名称 | 描述 | 约束级别 |
|----------|------|----------|
| **同簇非相交约束** | 同一进入（或退出）车道连接的所有路口内曲线，除首尾端点外不能有任何相交 | P2（可豁免） |
| **边界非相交约束** | 生成曲线不能与任何边界线相交 | P0（不可松弛） |
| **围栏非超出约束** | 生成曲线必须完全包含在路口面范围内 | P1（有限松弛） |
| **避障约束** | 曲线绝不允许穿过障碍物 | P0（不可松弛） |

**同簇非交约束的豁免情形：**

- **a1（结构性交叉）**：因特定连接关系导致的必然交叉（如多左转或多右转导致的调头车道与相邻车道的交叉），视为结构性豁免；
- **a2（避障强制交叉）**：因绕障导致不得不与相邻曲线交叉的情形，在障碍物影响范围内豁免，但障碍物影响范围外的位置逻辑上仍不能有交叉。

#### 2.2.3 约束优先级

```
P0（绝对不可违反）：避障 = 边界非交
P1（有条件松弛）  ：围栏非超出（上限为路沿边界）
P2（可豁免）      ：同簇非相交（a1/a2 豁免）
P3（尽力满足）    ：曲率平滑性
```

### 2.3 车道边线曲线生成需求

- 根据车道连通关系和左右边线推导路口内边线连接关系；
- 同时支持 G1 连续、非相交约束、局部避障；
- 按同一进入组和退出组逐个转向组处理；
- 相邻两车道的路口内边线，根据进入侧/退出侧是否共用同一边线，生成**共享边线**或**各自边线**：
  - **共享边线**：对相邻车道曲线按弧长重参数化后采样中间线，在首尾连接处强制拟合使端点 G1 连续；
  - **各自边线**：分别独立生成，逻辑同连通关系曲线。

### 2.4 精细路口面生成需求

- 收集路口相关的所有道路边缘线；
- 按拓扑顺序（首尾端点距离匹配）排序连接；
- 结合连通曲线端点，围合成精细路口多边形；
- 对围合结果做简单多边形校验（无自交），异常时以凸包兜底。

---

## 3. 技术选型

### 3.1 曲线表示方案

#### 候选方案对比

| 方案 | G1 保证 | 绕障灵活性 | 优化友好度 | 结论 |
|------|---------|-----------|-----------|------|
| 单段三次贝塞尔 | ✅ | ❌ 仅 2 个内控点，自由度不足 | ✅ | 过于受限 |
| **分段三次贝塞尔（G1 接头）** | ✅ | ✅ 段数可变 | ✅ | **主方案** |
| B 样条 / NURBS | ✅（需约束） | ✅ | 中 | 端点切线控制复杂 |
| Clothoid | ✅ | ❌ 解析形式难优化 | ❌ | 适合后处理，不适合直接优化 |
| 三次埃尔米特样条 | ✅ 天然 G1 | 中 | ✅ | 作为**初始解生成器** |

**最终选型：分段三次贝塞尔为主曲线表示，三次埃尔米特样条生成初始解。**

#### 选型理由

- 分段贝塞尔每段接头处强制位置和切线方向一致，天然保证 G1；
- 段数自适应可变，遇到复杂障碍时通过增加段数提升绕障能力；
- 控制点作为优化变量，与 L-BFGS 梯度优化天然兼容；
- 埃尔米特样条提供高质量初始解，使优化器从好的起点出发，减少迭代次数。

### 3.2 多约束求解方案

#### 候选方案对比

| 方案 | 多约束处理 | 避障协同 | 实现复杂度 | 结论 |
|------|-----------|---------|-----------|------|
| 解析几何规则排布 | ❌ | ❌ | 低 | 仅适合极简无障碍场景 |
| 势场法 | 中 | ✅ | 中 | 局部极小值问题严重 |
| RRT\* + 曲线拟合 | 中 | ✅ | 高 | 拓扑正确但光滑性差，多约束协同弱 |
| **罚函数梯度下降（L-BFGS）** | ✅ 统一目标函数 | ✅ SDF 罚项 | 中 | **主方案** |
| SQP / IPOPT | ✅ 严格约束 | ✅ | 很高（重依赖） | 备选（超大路口或极高精度需求） |

**最终选型：统一罚函数 + L-BFGS 优化为核心，IPOPT 作为重型场景备选。**

#### 选型理由

- 所有约束以加权罚函数形式统一进入同一目标函数，协同求解而非分步处理；
- L-BFGS 利用历史梯度信息拟合 Hessian，对高维控制点变量收敛快；
- 外层自适应权重调节：违反度越高的约束对应权重动态增大，避免单一约束主导；
- 避障与非交叉约束通过豁免标记机制协调，避免两者硬冲突。

### 3.3 几何计算库选型

#### 详细对比

| 功能需求 | Clipper2 | Boost.Geometry | GEOS |
|---------|----------|---------------|------|
| 多边形布尔运算 | ✅ 极强，整数坐标 | ✅ | ✅ 完整 OGC |
| 空间索引 R-tree | ❌ 无 | ✅ 优秀 | ✅ STRtree |
| 点/线距离计算 | ❌ 无 | ✅ | ✅ |
| 多边形 buffer 膨胀 | ❌ 无 | △ 有限 | ✅ 圆角化极强 |
| 线段/折线求交 | △ 仅多边形边 | ✅ | ✅ |
| Prepared geometry | ❌ | ❌ | ✅ 高效重复查询 |
| 浮点坐标精度 | △ 需整数缩放 | ✅ double | ✅ double |
| 开源协议 | Boost/MIT | BSL-1.0 | **LGPL-2.1** |
| 编译/依赖体量 | 极轻（header+2cpp） | 重（Boost 全家桶） | 中等，独立库 |
| CMake FetchContent | ✅ 极好 | △ 需裁剪 | △ 需系统安装或手动 |
| C++ API 稳定性 | ✅ | ✅ | △ 跨主版本有 breaking change |

#### GEOS 的关键限制

**LGPL-2.1 协议**：闭源商业项目必须以**动态链接**方式使用 GEOS（.so/.dll），不能静态链接，否则需开放使用部分源码。车载/嵌入式部署场景需特别注意交付方式。

**C++ API 不稳定**：GEOS C++ API 在主版本间存在 breaking change（如 3.10 → 3.12 的 `CoordinateSequence` 构造方式变化）。稳定接口是 C API（`geos_c.h`），但极为繁琐（每次调用需传 Context Handle，手动管理内存）。建议在项目内封装一个 RAII 适配层。

#### 最终选型：Clipper2 + GEOS（替换 Boost.Geometry）

| 库 | 职责 | 理由 |
|----|------|------|
| **Clipper2** | 多边形布尔运算（围栏裁剪、障碍合并） | 整数坐标无精度抖动，MIT，header-only 友好 |
| **GEOS** | 空间查询（STRtree）、buffer 膨胀、线段求交、Prepared geometry | 功能完整，完全替换 Boost.Geometry，去掉 Boost 全家桶依赖 |
| **Eigen** | 线性代数、优化变量管理 | 无争议的 C++ 线性代数标准 |

Boost.Geometry 从依赖中**完全移除**，消除 Boost 全家桶的编译负担。

---

## 4. 系统架构

### 4.1 整体 Pipeline

```
输入数据（IntersectionInput）
    │
    ▼
┌─────────────────────────────────────┐
│  TopologyValidator                   │  阶段0：拓扑一致性校验
│  - 车道组/边线数量一致性             │
│  - 右侧通行规则验证                  │
│  - 转向类型与几何方向一致性          │
│  - 围栏面简单多边形检验              │
└──────────────┬──────────────────────┘
               │ 通过（errors 为空）
               ▼
┌─────────────────────────────────────┐
│  SDFField::build()                   │  阶段1：SDF 预计算
│  - 障碍物 Minkowski 膨胀（GEOS）     │
│  - 合并相邻障碍（union）             │
│  - 栅格化 SDF（0.2m 精度）           │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  GlobalCoordinator                   │  阶段2：全局协调
│  - 估计各连通关系期望路径带          │
│  - 建立跨方向冲突图                  │
│  - 图着色分组（同色并行，跨色有序）  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  InfeasibilityDetector              │  阶段3：无解预检测
│  - BFS 可达性（C 类：拓扑死锁）      │
│  - 通道宽度检测（A 类：过窄）        │
│  - 围栏-障碍夹断检测（B 类）         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  ConnectivityGenerator              │  阶段4：连通曲线生成（核心）
│  ├─ ClusterOrderSolver（拓扑预排序）  │
│  ├─ HermiteInit（初始解生成）        │
│  ├─ PenaltyCost（统一目标函数）      │
│  ├─ LBFGSSolver（优化求解）          │
│  ├─ AdaptiveRefine（自适应分段）     │
│  └─ ElasticBandSmooth（后处理平滑）  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  LaneEdgeGenerator                  │  阶段5：车道边线生成
│  - 共享/各自边线判断                 │
│  - 弧长重参数化中间线采样            │
│  - G1 端点拟合                       │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  FineAreaGenerator                  │  阶段6：精细路口面生成
│  - 边缘线拓扑排序                    │
│  - 端点围合                          │
│  - 自交校验 + 凸包兜底               │
└──────────────┬──────────────────────┘
               │
               ▼
          输出数据（IntersectionOutput）
```

### 4.2 模块间依赖关系

```
types.h（数据类型）
    ├── curve/          ← 被 lane_connector、area_generator 依赖
    ├── optimizer/      ← 依赖 curve/，被 lane_connector 依赖
    ├── constraints/    ← 依赖 curve/，被 optimizer、lane_connector 依赖
    ├── lane_connector/ ← 依赖 curve、optimizer、constraints
    └── area_generator/ ← 依赖 curve
```

---

## 5. 数据模型设计

### 5.1 基础几何类型

```cpp
// types.h

using Vec2d = Eigen::Vector2d;
using VecXd = Eigen::VectorXd;

struct LineString2d {
    std::vector<Vec2d> points;
};

struct Polygon2d {
    std::vector<Vec2d> outer;              // 外环，CCW 方向
    std::vector<std::vector<Vec2d>> holes; // 内环（孔洞），CW 方向
    bool isSimple() const;                 // 无自交检验
};

struct BoundingBox2d {
    Vec2d min_pt, max_pt;
    bool intersects(const BoundingBox2d& other) const;
    bool contains(const Vec2d& pt) const;
};
```

### 5.2 车道与车道组

```cpp
using LaneId      = std::string;
using LaneGroupId = std::string;
using LaneEdgeId  = std::string;

// 车道边线：路口内/外共用此结构，is_shared 明确标记共享关系
struct LaneEdge {
    LaneEdgeId   id;
    LineString2d geometry;
    bool         is_shared = false;
    // 共享时填写：哪两条车道共享此边线
    std::optional<std::pair<LaneId, LaneId>> shared_by;
};

struct Lane {
    LaneId     id;
    LaneEdgeId left_edge_id;   // 以通行方向为准的左侧边线
    LaneEdgeId right_edge_id;  // 右侧边线
    double     width;          // 车道设计宽度（m）
};

enum class GroupRole { Entry, Exit };

struct LaneGroup {
    LaneGroupId          id;
    GroupRole            role;
    std::vector<LaneId>  lanes;       // 从内（左）到外（右）有序排列
    std::vector<LaneEdgeId> boundaries; // N条车道 → N+1条边线
    Vec2d                direction;   // 通行方向单位向量
    Vec2d                ref_point;   // 进入/退出参考点（路口边缘处）
};
```

### 5.3 连通关系

```cpp
enum class TurnType {
    UTurnLeft,   // 左调头
    TurnLeft,    // 左转
    Straight,    // 直行
    TurnRight,   // 右转
    UTurnRight   // 右调头
};

// 分叉/汇合信息（1:N / N:1 场景）
struct DivergeMergeInfo {
    enum class Type { None, Diverge, Merge } type = Type::None;
    // 分叉/汇合点距进入端点的沿曲线弧长偏移（m）
    double offset_arc_length = 0.0;
    // 分叉/汇合处的横向位置（相对于通行方向）
    double lateral_offset = 0.0;
};

struct Connectivity {
    std::string     id;
    LaneId          entry_lane_id;
    LaneId          exit_lane_id;
    TurnType        turn_type;
    DivergeMergeInfo dm_info;  // 1:N/N:1 场景下的分叉汇合描述
};
```

### 5.4 障碍物与边界

```cpp
struct Obstacle {
    std::string id;
    Polygon2d   geometry;
    // 预计算：buffer 膨胀后的多边形（由 SDFField::build() 填充）
    Polygon2d   buffered_geometry;
};

enum class BoundaryType {
    RoadEdge,       // 道路边缘线（最强约束）
    MedianStrip,    // 隔离带边线
    GreenBelt,      // 绿化带边线
    Other
};

struct Boundary {
    std::string  id;
    BoundaryType type;
    LineString2d geometry;
};
```

### 5.5 路口面与附属要素

```cpp
struct StopLine {
    std::string  id;
    LineString2d geometry;
    // 明确关联的车道组（用于提取进入端点切线方向）
    LaneGroupId  associated_group_id;
    Vec2d        normal_direction;  // 停止线法向 = 进入切线方向
};

struct Crosswalk {
    std::string id;
    Polygon2d   geometry;
    Vec2d       crossing_direction; // 行人通行方向（曲线穿越时应近似垂直）
};

struct IntersectionArea {
    Polygon2d coarse_area;  // 粗略路口面（输入）
    Polygon2d fine_area;    // 精细路口面（输出，由 FineAreaGenerator 生成）
};
```

### 5.6 输出结构

```cpp
enum class CurveStatus {
    OK,            // 完全满足所有约束
    WarnA2,        // 含 D 类障碍强制交叉豁免（a2），局部非交叉
    Degraded,      // B 类严重夹断，退化为直线段
    Infeasible     // C 类拓扑死锁，曲线为 null
};

struct ViolationInfo {
    enum class InfeasibilityType {
        None, NarrowPassage, Sandwich, TopologicalBlock, ForcedCross
    };
    InfeasibilityType type            = InfeasibilityType::None;
    double max_obstacle_penetration   = 0.0;  // >0 表示仍有穿障
    double max_fence_overflow         = 0.0;
    double fence_expansion_applied    = 0.0;  // B 类围栏松弛量
    std::vector<Vec2d> exempt_crosses;        // a2 豁免的交叉点坐标
    std::string reason;                       // 人工可读说明
};

struct ConnectivityCurve {
    std::string      id;
    LaneId           entry_lane_id;
    LaneId           exit_lane_id;
    TurnType         turn_type;

    // 分段贝塞尔曲线（Infeasible 时为 nullopt）
    std::optional<BezierCurve> curve;

    CurveStatus  status    = CurveStatus::OK;
    ViolationInfo violation;
};

struct IntersectionOutput {
    std::vector<ConnectivityCurve> connectivity_curves;
    std::vector<LaneEdge>          lane_edges;   // 路口内车道边线
    IntersectionArea               area;
    // 生成耗时统计（ms）
    struct PerfStats {
        double sdf_build_ms, precheck_ms, optimize_ms,
               smooth_ms, edge_gen_ms, area_gen_ms;
    } perf;
};
```

---

## 6. 核心算法设计

### 6.1 统一罚函数优化框架

#### 6.1.1 目标函数

所有约束统一进入同一目标函数，协同求解：

```
J = J_smooth
  + λ₁ · J_obstacle    // 避障罚项
  + λ₂ · J_boundary    // 边界非交罚项
  + λ₃ · J_fence       // 围栏超出罚项
  + λ₄ · J_cluster     // 同簇非交罚项
  + λ₅ · J_crosswalk   // 人行横道角度软约束
```

**优化变量**：每条曲线的中间控制点（端点位置与切线方向固定，仅内控点和切线幅值自由）。

对于分段三次贝塞尔（N 段）：每段 2 个内控点，共 `2N` 个 `Vec2d` 变量（`4N` 个标量自由度）。

#### 6.1.2 各罚项设计

```cpp
// optimizer/penalty_cost.h

struct PenaltyCost {
    // ---- 平滑项：离散曲率积分 ----
    // 对曲线按弧长采样 M 个点，计算局部曲率 κ_i
    // J_smooth = Σ κ_i² · Δs_i  （曲率平方弧长积分）
    // 有解析梯度（对控制点求偏导）
    double computeSmoothCost(const VecXd& x, VecXd& grad) const;

    // ---- 避障罚项：SDF barrier ----
    // 对曲线均匀采样，查询 SDF 值 d_i
    // J_obstacle = Σ max(0, r_clearance - d_i)²
    // 梯度通过 SDF 双线性插值获取
    double computeObstaclePenalty(const VecXd& x, VecXd& grad,
                                  const SDFField& sdf) const;

    // ---- 边界非交罚项 ----
    // 检测曲线采样点序列与边界线段的相交情况
    // 相交时：以穿越深度（距离边界的有符号距离）作为惩罚量
    double computeBoundaryPenalty(const VecXd& x, VecXd& grad,
                                  const std::vector<Boundary>& bounds) const;

    // ---- 围栏超出罚项 ----
    // 采样点到围栏多边形的有符号距离（外部为正，内部为负）
    // 仅对距离 > 0（在围栏外）的点收罚
    double computeFencePenalty(const VecXd& x, VecXd& grad,
                               const Polygon2d& fence) const;

    // ---- 同簇非交罚项（分区域豁免）----
    // 对非豁免的曲线对，检测交叉点，在非障碍影响区域收罚
    double computeClusterCrossPenalty(const VecXd& x, VecXd& grad,
                                      const std::vector<CurvePair>& pairs,
                                      const SDFField& sdf) const;

    // ---- 人行横道角度软约束 ----
    // 曲线穿越人行横道区域时，切线方向与横道法向夹角收软罚
    // J_crosswalk = Σ max(0, |θ_i| - θ_max)²
    double computeCrosswalkPenalty(const VecXd& x, VecXd& grad,
                                   const std::vector<Crosswalk>& crosswalks) const;

    double operator()(const VecXd& x, VecXd& grad);
};
```

#### 6.1.3 自适应权重更新

```cpp
// 外层迭代：验证约束违反度，更新对应权重
struct AdaptiveWeightUpdater {
    double w_smooth    = 1.0;
    double w_obstacle  = 10.0;  // 初始权重：避障优先级最高
    double w_boundary  = 8.0;
    double w_fence     = 5.0;
    double w_cluster   = 3.0;
    double w_crosswalk = 0.5;   // 软约束权重较低

    void update(const ValidationResult& vr) {
        // 违反度越高，对应权重翻倍（上限为初始值 × 16）
        if (vr.obstacle_penetration > 1e-3)
            w_obstacle = std::min(w_obstacle * 2.0, 160.0);
        if (vr.boundary_cross > 1e-3)
            w_boundary = std::min(w_boundary * 2.0, 128.0);
        if (vr.fence_overflow > 1e-3)
            w_fence = std::min(w_fence * 2.0, 80.0);
        if (vr.cluster_cross > 0 && !vr.has_exempt_cross)
            w_cluster = std::min(w_cluster * 1.5, 48.0);
    }
};
```

### 6.2 同簇非交约束拓扑预处理

#### 6.2.1 排布策略

以**直行为基准**，向左右两侧展开排布：

```
同一进入方向的车道（从内到外）：
  最内侧  →  调头（a1 豁免）
  ↓        左转
  ↓        直行（基准，优先保证不交叉）
  ↓        直行
  ↓        右转
  最外侧  →  调头（a1 豁免）

排布顺序决定曲线间的横向顺序约束：
  左侧车道的所有曲线在拓扑上应始终位于右侧车道曲线的左侧
  （相对于路口中心坐标系）
```

#### 6.2.2 豁免判断

```cpp
// constraints/cluster_order.h

enum class CrossExemption {
    None,              // 普通车道，严格约束
    StructuralCross,   // a1：结构性交叉（调头车道）
    ObstacleCross      // a2：因避障被迫交叉
};

struct ClusterOrderSolver {
    // 预处理：对每个进入/退出车道的连通关系按几何顺序排列
    void buildTopologyOrder(const std::vector<Connectivity>& conns,
                            const std::vector<LaneGroup>& groups);

    // 判断是否为 a1 结构性豁免
    // 规则：调头车道（UTurnLeft/UTurnRight）与任意相邻车道的交叉视为 a1
    bool isStructuralExempt(const ConnectivityId& a,
                            const ConnectivityId& b) const;

    // 优化中动态标记 a2：交叉点到最近障碍的 SDF 距离 < 阈值
    void markObstacleExempt(CurvePair& pair,
                            const Vec2d& cross_pt,
                            const SDFField& sdf,
                            double influence_radius = 1.5); // m

    // 获取需要软约束的非豁免曲线对列表
    std::vector<CurvePair> getNonExemptPairs(LaneId entry_or_exit) const;
};
```

### 6.3 初始解生成（埃尔米特样条）

#### 6.3.1 正常情形

```cpp
// curve/hermite_init.h

BezierCurve buildInitialCurve(
    const Vec2d& p0, const Vec2d& t0,  // 入口点、切线方向（单位向量）
    const Vec2d& p1, const Vec2d& t1,  // 出口点、切线方向
    const SDFField& sdf,
    const Polygon2d& fence)
{
    // 1. 在 SDF 场上做最大间距路径（A* 变体）
    //    代价 = 路径长度 - α × SDF(当前格)
    //    使路径自然居中于通道（Voronoi 骨架近似）
    auto skeleton_pts = sdfMaxClearancePath(sdf, fence, p0, p1);

    // 2. 三次埃尔米特样条拟合骨架点
    //    端点切线 = t0, t1（G1 硬约束）
    //    内部结点保持 C2 连续
    auto spline = fitHermiteSpline(skeleton_pts, p0, t0, p1, t1);

    // 3. 转换为分段贝塞尔
    return hermiteToBezier(spline);
}
```

#### 6.3.2 特殊情形：反向切线（调头场景）

```cpp
double angle = angleBetween(t0, t1); // 返回 [0, π]

if (angle > M_PI * 0.85) {
    // 切线近乎反向（>153°）→ 强制插入中间锚点
    // 锚点位于路口中心区域，将反向连接拆为两段正向连接
    Vec2d mid_anchor = computeUTurnAnchor(p0, t0, p1, t1, fence, sdf);
    return buildTwoSegmentUTurn(p0, t0, mid_anchor, p1, t1);
}
```

### 6.4 SDF 场预计算

```cpp
// optimizer/sdf_field.h

class SDFField {
public:
    // 构建 SDF 栅格
    // buffer_radius：障碍物 Minkowski 膨胀半径
    // cell_size：栅格分辨率（预检测用 0.5m，优化用 0.2m）
    void build(const BoundingBox2d& roi,
               const std::vector<Obstacle>& obstacles,
               double cell_size    = 0.2,
               double buffer_radius = 0.4);

    // 双线性插值查询距离和梯度（用于优化梯度计算）
    std::pair<double, Vec2d> queryWithGrad(const Vec2d& pt) const;

    // 判断点是否在安全区域内
    bool isSafe(const Vec2d& pt, double clearance = 0.1) const;

    // 增量更新：仅重算指定 BBox 内的格子
    void updateRegion(const BoundingBox2d& dirty_region,
                      const std::vector<Obstacle>& obstacles);

private:
    double              cell_size_;
    BoundingBox2d       roi_;
    int                 rows_, cols_;
    std::vector<double> grid_;          // SDF 值，到膨胀后障碍边界的距离
    // >0：安全区域；≤0：在障碍内（穿障）

    // 膨胀量自适应计算
    static double computeBufferRadius(double lane_width,
                                      double min_corridor_width) {
        double max_safe  = (min_corridor_width - lane_width) * 0.5;
        double preferred = lane_width * 0.4;
        return std::min(preferred, max_safe * 0.8); // 留 20% 余量
    }
};
```

### 6.5 L-BFGS 求解器

```cpp
// optimizer/lbfgs_solver.h

struct LBFGSConfig {
    int    max_iter      = 200;
    double grad_tol      = 1e-5;
    double func_tol      = 1e-8;
    int    history_size  = 10;    // L-BFGS 历史向量数
    bool   enable_wolfe  = true;  // Wolfe 线搜索条件
};

class LBFGSSolver {
public:
    explicit LBFGSSolver(const LBFGSConfig& cfg = {});

    // 冷启动：从 x0 出发优化
    SolveResult solve(PenaltyCost& cost, const VecXd& x0);

    // 热启动：从上一次解附近出发（分段后重优化使用）
    SolveResult solveWarm(PenaltyCost& cost, const VecXd& x_warm);

    struct SolveResult {
        VecXd    x;
        double   final_cost;
        int      iterations;
        bool     converged;
    };
};
```

### 6.6 自适应分段（折角修复）

```cpp
// curve/bezier.h

struct AdaptiveRefineResult {
    std::vector<BezierSegment> segments;
    bool was_split;  // 是否发生分裂（触发热启动重优化）
};

AdaptiveRefineResult adaptiveRefine(
    const BezierCurve& curve,
    const SDFField& sdf,
    double kappa_max = 0.25,       // 最大允许曲率（m⁻¹），对应 R_min = 4m
    double penetration_tol = 0.05) // 穿障容忍量（m）
{
    auto segs = curve.segments;

    for (int iter = 0; iter < 4; ++iter) {
        std::vector<BezierSegment> next;
        bool split_this_round = false;

        for (const auto& seg : segs) {
            double kappa   = maxCurvature(seg, /*samples=*/20);
            double min_sdf = minSDFAlongCurve(seg, sdf, /*samples=*/20);

            if (kappa > kappa_max || min_sdf < penetration_tol) {
                // 在曲率最大处 or SDF 最小处做 de Casteljau 分裂
                double t_star = findWorstPoint(seg, sdf);
                auto [left, right] = seg.splitAt(t_star);
                // 分裂点处：位置和切线自动满足 G1
                next.push_back(left);
                next.push_back(right);
                split_this_round = true;
            } else {
                next.push_back(seg);
            }
        }
        segs = next;
        if (!split_this_round) break;
    }

    return {segs, /* was_split */ segs.size() > curve.segments.size()};
}
```

### 6.7 全局跨方向协调

```cpp
// lane_connector/connectivity_generator.h

struct GlobalCoordinator {
    // 步骤1：估计每条连通关系的期望路径带（BBox 估计）
    void estimatePathBounds(const std::vector<Connectivity>& conns,
                            const std::vector<LaneGroup>& groups);

    // 步骤2：建立冲突图（BBox 相交 → 有冲突边）
    ConflictGraph buildConflictGraph();

    // 步骤3：图着色分组
    // 优先级：直行 > 左转 > 右转 > 调头（高优先级先占据空间）
    std::vector<OptGroup> colorAndGroup(const ConflictGraph& g);

    // 步骤4：后优化组将先优化组曲线作为软障碍加入 SDF
    // soft_weight 控制软障碍的排斥强度（比硬障碍弱）
    void addSoftObstacleFromPriorGroup(SDFField& sdf,
                                       const OptGroup& prior_group,
                                       double soft_weight = 0.4);

    // 步骤5：同色组内并行优化
    void optimizeGroup(OptGroup& group,
                       PenaltyCost& cost_fn,
                       LBFGSSolver& solver);
};
```

---

## 7. 无解场景检测与处理

### 7.1 四类无解场景分类

| 类型 | 描述 | 几何根因 | 可恢复性 |
|------|------|----------|----------|
| **A 类（通道过窄）** | 通道宽度不足以容纳所有需通过的曲线 | 通道宽度 < Σ 车道宽 × 安全系数 | ✅ 可恢复（豁免 a2 交叉） |
| **B 类（围栏-障碍夹断）** | 障碍物紧靠围栏，绕左穿障、绕右越界 | `d(obstacle, fence) < clearance` | △ 有限可恢复（局部松弛围栏） |
| **C 类（拓扑死锁）** | 不存在任何不穿障的连通路径 | BFS 在 SDF 场上不可达 | ❌ 不可恢复（数据问题） |
| **D 类（强制交叉锁死）** | 避障导致曲线交叉，且交叉区域被另一曲线的避障需求锁死 | 两曲线各自绕障后的轨迹在非障碍区域相交 | ✅ 可恢复（标记 a2 豁免） |

### 7.2 预检测实现

```cpp
// constraints/infeasibility_detector.h

struct PreCheckResult {
    bool topological_block    = false;  // C 类
    bool narrow_passage       = false;  // A 类
    bool fence_sandwich       = false;  // B 类
    double min_corridor_width = 0.0;
    ViolationInfo::InfeasibilityType type;
};

PreCheckResult preCheck(
    const SDFField& sdf_coarse,        // 粗粒度 SDF（0.5m），仅用于预检测
    const Polygon2d& fence,
    const Vec2d& entry_pt,
    const Vec2d& exit_pt,
    double required_width,             // = Σ 经过此通道的车道宽度 × 1.2
    const std::vector<Boundary>& boundaries)
{
    PreCheckResult r;

    // C 类：BFS 可达性
    // 在 SDF > clearance_min（0.3m）的格子上做 BFS
    r.topological_block = !bfsReachable(sdf_coarse, fence, entry_pt,
                                        exit_pt, /*min_clearance=*/0.3);

    // A 类：沿初始直线段采样，统计最小通道宽度
    // 通道宽度 ≈ 采样点 SDF × 2.0（双侧估计）
    double min_w = std::numeric_limits<double>::max();
    for (int i = 1; i < 20; ++i) {
        double t = i / 20.0;
        Vec2d  pt = (1-t) * entry_pt + t * exit_pt;
        if (fence.contains(pt)) {
            auto [d, _] = sdf_coarse.queryWithGrad(pt);
            min_w = std::min(min_w, d * 2.0);
        }
    }
    r.min_corridor_width = min_w;
    r.narrow_passage     = (min_w < required_width * 1.2);

    // B 类：检测障碍物轮廓到围栏边界的最小间距
    r.fence_sandwich = detectSandwich(sdf_coarse, fence, /*clearance=*/0.5);

    // 确定类型优先级
    if (r.topological_block)  r.type = ViolationInfo::InfeasibilityType::TopologicalBlock;
    else if (r.fence_sandwich) r.type = ViolationInfo::InfeasibilityType::Sandwich;
    else if (r.narrow_passage) r.type = ViolationInfo::InfeasibilityType::NarrowPassage;

    return r;
}
```

### 7.3 B 类：围栏局部松弛

```cpp
struct FenceRelaxResult {
    bool      success;
    Polygon2d relaxed_fence;
    double    max_expansion;   // 实际扩展量（m），用于日志
};

FenceRelaxResult tryRelaxFence(
    const Polygon2d& original_fence,
    const std::vector<Boundary>& road_edges,  // 路沿硬约束（不可超出）
    const Vec2d& conflict_center,
    double max_expansion = 1.5)               // 最多扩展 1.5m
{
    // 在冲突区域附近局部外扩围栏
    auto expanded = localExpandPolygon(original_fence,
                                       conflict_center,
                                       max_expansion);

    // 硬约束：扩展后不能超出路沿线
    for (const auto& edge : road_edges) {
        if (edge.type == BoundaryType::RoadEdge
            && intersects(expanded, edge.geometry)) {
            // 扩展越出路沿 → B 类退化为 C 类，不可恢复
            return {false, {}, 0.0};
        }
    }
    return {true, expanded, max_expansion};
}
```

### 7.4 D 类：优化中动态识别与豁免

```cpp
// 在每轮自适应权重更新时调用
void checkAndExemptObstacleCross(
    std::vector<CurvePair>& pairs,
    const SDFField& sdf,
    ClusterOrderSolver& cluster_solver,
    double influence_radius = 1.5)  // 障碍影响半径（m）
{
    for (auto& pair : pairs) {
        if (pair.exempt != CrossExemption::None) continue;

        auto crossings = detectCrossings(pair.curve_a, pair.curve_b);
        for (const auto& cross_pt : crossings) {
            auto [d_obs, _] = sdf.queryWithGrad(cross_pt);
            if (d_obs < influence_radius) {
                // 交叉点在障碍影响范围内 → D 类，标记 a2 豁免
                cluster_solver.markObstacleExempt(pair, cross_pt,
                                                   sdf, influence_radius);
            }
            // 否则：交叉不在障碍附近，加大 w_cluster 继续惩罚
        }
    }
}
```

### 7.5 降级兜底策略

| 策略 | 适用场景 | 输出 |
|------|----------|------|
| **最小违反输出** | A 类 / D 类：仍有轻微交叉但无穿障 | 输出 `WarnA2` 状态曲线，携带 `exempt_crosses` |
| **退化直线** | B 类严重夹断 | 输出 `Degraded` 状态的端点连线，标注最大 violation |
| **null 曲线 + 上报** | C 类拓扑死锁 | `Infeasible` + `InfeasibilityReport`，调用方决策 |

```cpp
ConnectivityCurve applyFallback(
    const PreCheckResult& precheck,
    const Vec2d& p0, const Vec2d& p1)
{
    ConnectivityCurve out;

    switch (precheck.type) {
    case ViolationInfo::InfeasibilityType::TopologicalBlock:
        out.curve   = std::nullopt;
        out.status  = CurveStatus::Infeasible;
        out.violation.reason = "No obstacle-free path exists (BFS unreachable)";
        break;

    case ViolationInfo::InfeasibilityType::Sandwich:
        // 尝试松弛围栏后重试；若仍失败则退化为直线
        out.curve  = makeStraightLine(p0, p1);
        out.status = CurveStatus::Degraded;
        out.violation.reason = "Obstacle-fence sandwich; degraded to straight line";
        break;

    default:
        // A/D 类：让优化器继续，豁免机制处理
        break;
    }
    return out;
}
```

---

## 8. 曲线形态质量保障

### 8.1 三类形态缺陷根因

| 缺陷 | 表现 | 几何根因 |
|------|------|----------|
| **鼓肚子** | 曲线在绕障处向外过度膨胀 | SDF 障碍边缘梯度陡峭，控制点被排斥力推出过远 |
| **折角 / 大角度转弯** | 曲线中部出现局部大曲率突变 | 单段贝塞尔自由度不足，强行绕位于中段的障碍 |
| **局部震荡** | 曲线在障碍边缘处来回抖动 | SDF 梯度方向不稳定，与曲率罚项在优化中反复拉扯 |

**核心认识：三类问题不能靠单纯调整优化权重解决，必须用结构性手段。**

### 8.2 四步协同修复方案

各步骤有严格的执行顺序和依赖关系：

#### 步骤1：障碍 Minkowski 膨胀（解决鼓肚子根因）

在 SDF 构建前对障碍多边形做膨胀，使优化器感知"更大的障碍"，曲线自然在更远处绕行：

```cpp
// 使用 GEOS buffer，JOIN_ROUND 确保凸角处圆滑
// 圆滑的障碍轮廓 → SDF 梯度平缓 → 控制点不被推出过多

auto geom    = toGEOS(obstacle);
auto buffered = geom->buffer(buffer_radius, /*quadSegs=*/8); // 8 段逼近圆弧

// 膨胀量自适应：不超过通道半宽的 80%
double buffer_radius = computeBufferRadius(lane_width, min_corridor_width);
// buffer_radius ∈ [0.3m, 0.8m]

// 相邻障碍合并（避免曲线钻进细缝）
auto merged = geosUnion(all_buffered_obstacles);
```

#### 步骤2：通道中心线引导初始解（解决偏斜根因）

以 SDF 场最大间距路径作为初始曲线骨架，保证初始解居中于通道：

```cpp
// A* 变体：节点代价 = 路径长度 - α × SDF(pt)
// SDF 越大（离障碍越远）代价越低，路径自然走通道中间
std::vector<Vec2d> sdfMaxClearancePath(
    const SDFField& sdf, const Polygon2d& fence,
    const Vec2d& start, const Vec2d& goal,
    double alpha = 2.0)  // 中间线引导强度
{
    // 在 fence 内、SDF > 0 的格子上做 A*
    // g(n) = 累积路径长，h(n) = Euclidean dist to goal
    // cost(edge) = edge_length - alpha × sdf(neighbor)
    // ...（标准 A* 实现）
}
```

#### 步骤3：自适应分段（解决折角根因）

在优化后检测曲率超阈值段，自动分裂并热启动重优化：

```cpp
AdaptiveRefineResult result = adaptiveRefine(curve, sdf, kappa_max);

if (result.was_split) {
    // 分裂后控制点作为热启动初始值，重新优化
    // 此时段数增加，自由度足够，优化更易收敛至平滑解
    VecXd x0 = extractControlPoints(result.segments);
    solver.solveWarm(cost_fn, x0);
}
```

#### 步骤4：弹性带后处理平滑（解决震荡根因）

优化器收敛后，对离散采样点做受约束迭代平滑：

```cpp
// curve/curve_utils.h

std::vector<Vec2d> elasticBandSmooth(
    const std::vector<Vec2d>& pts,  // 首尾固定
    const SDFField& sdf,
    const Polygon2d& fence,
    double kappa_max,
    double move_step = 0.03,        // 每步移动量（m）
    int max_iter = 50)
{
    auto result = pts;
    int N = result.size();

    for (int iter = 0; iter < max_iter; ++iter) {
        bool changed = false;
        for (int i = 1; i < N-1; ++i) {
            double kappa = localCurvature(result[i-1], result[i], result[i+1]);
            if (kappa <= kappa_max) continue;

            // 沿远离曲率圆心方向移动（展平弯曲）
            Vec2d center    = circumcenter(result[i-1], result[i], result[i+1]);
            Vec2d dir       = (result[i] - center).normalized();
            Vec2d candidate = result[i] + dir * move_step;

            // 移动后须回查 SDF 和围栏，确保 P0 约束不退化
            auto [d_sdf, _] = sdf.queryWithGrad(candidate);
            if (d_sdf > 0.1 && fence.contains(candidate)) {
                result[i] = candidate;
                changed   = true;
            }
        }
        if (!changed) break;
    }
    // 平滑后离散点重新拟合为贝塞尔曲线（保持端点 G1）
    return result;
}
```

#### 四步约束保证

> **每一步的操作都必须回查 SDF 和围栏，确保不违反 P0 约束（避障/边界）。**
> 步骤 1 膨胀量不超过通道半宽；步骤 4 每次移动后回查 SDF > 0.1m 才接受。

### 8.3 人行横道穿越角度约束

```cpp
// 曲线穿越人行横道时，切线方向与横道法向夹角的软约束
// 推荐阈值：θ_max = 15°（城市道路设计规范）

double computeCrosswalkPenalty(
    const BezierCurve& curve,
    const Crosswalk& cw)
{
    // 检测曲线与人行横道多边形的交点集合
    auto intersect_pts = curvePolygonIntersections(curve, cw.geometry);
    double cost = 0.0;

    for (const auto& [pt, t] : intersect_pts) {
        Vec2d tangent = curve.tangentAt(t).normalized();
        double cos_a  = std::abs(tangent.dot(cw.crossing_direction));
        // cos_a 接近 1 → 切线接近横道方向（不垂直）→ 惩罚
        double angle_violation = std::acos(std::min(cos_a, 1.0))
                                  - (M_PI/2 - deg2rad(15.0));
        if (angle_violation < 0)
            cost += angle_violation * angle_violation;
    }
    return cost;
}
```

---

## 9. 工程健壮性设计

### 9.1 拓扑一致性校验（生成前置门卫）

```cpp
// 在 IntersectionGenerator::generate() 入口强制执行
// 有致命 error 时直接返回，不进入后续流程

struct TopologyValidator {
    struct ValidationReport {
        std::vector<std::string> errors;    // 致命，必须中止
        std::vector<std::string> warnings;  // 警告，继续但降级
        bool is_valid() const { return errors.empty(); }
    };

    ValidationReport validate(const IntersectionInput& input) {
        ValidationReport r;

        // 1. 车道组内车道数 / 边线数一致性
        //    N 条车道 → N+1 条边线
        for (const auto& group : input.lane_groups) {
            if (group.boundaries.size() != group.lanes.size() + 1)
                r.errors.push_back("Group " + group.id
                    + ": lane/boundary count mismatch");
        }

        // 2. 右侧通行规则校验（叉积判断相对位置）
        for (const auto& dir : input.directions)
            if (!isEntryOnRightOfExit(dir))
                r.warnings.push_back("Direction " + dir.id
                    + ": entry not on right of exit (RHT violation?)");

        // 3. 转向类型与几何方向一致性
        for (const auto& conn : input.connectivities) {
            TurnType inferred = inferTurnType(conn, input);
            if (inferred != conn.turn_type)
                r.errors.push_back("Connectivity " + conn.id
                    + ": declared turn type conflicts with geometry");
        }

        // 4. 围栏面简单多边形检验（无自交）
        if (!input.area.coarse_area.isSimple())
            r.errors.push_back("Coarse area polygon is self-intersecting");

        // 5. 停止线关联车道组存在性校验
        for (const auto& sl : input.stop_lines)
            if (!input.laneGroupExists(sl.associated_group_id))
                r.warnings.push_back("StopLine " + sl.id
                    + ": referenced group not found");

        return r;
    }
};
```

### 9.2 数值稳定性防护

```cpp
// 贝塞尔 de Casteljau 在 t 接近 0/1 时的精度防护
double safeEvaluate(const BezierSegment& seg, double t) {
    constexpr double EPS = 1e-4;
    if (t < EPS)
        return seg.p0 + t * 3.0 * (seg.p1 - seg.p0); // 一阶泰勒
    if (t > 1.0 - EPS)
        return seg.p3 + (t - 1.0) * 3.0 * (seg.p3 - seg.p2);
    return deCasteljau(seg, t);
}

// 曲线交叉检测的容差分层
// 几何层：1e-6 m（数值计算精度）
// 业务层：0.01 m（10cm，避免端点共享被误判为交叉）
bool curvesIntersectBusiness(const BezierCurve& a,
                              const BezierCurve& b) {
    auto crossings = findIntersections(a, b, /*tol=*/1e-6);
    return std::any_of(crossings.begin(), crossings.end(),
        [&](const Vec2d& pt) {
            return distToAllEndpoints(pt, a, b) > 0.01;
        });
}

// L-BFGS 梯度数值检验（仅 Debug 模式）
#ifndef NDEBUG
void verifyGradient(PenaltyCost& cost, const VecXd& x, double h = 1e-5) {
    VecXd grad_analytical(x.size()), grad_numerical(x.size());
    double f0 = cost(x, grad_analytical);
    for (int i = 0; i < x.size(); ++i) {
        VecXd xp = x; xp[i] += h;
        VecXd xm = x; xm[i] -= h;
        VecXd tmp;
        grad_numerical[i] = (cost(xp, tmp) - cost(xm, tmp)) / (2*h);
    }
    double rel_err = (grad_analytical - grad_numerical).norm()
                   / (grad_numerical.norm() + 1e-10);
    assert(rel_err < 1e-3 && "Gradient check failed");
}
#endif
```

### 9.3 精细路口面生成的边界拼接

```cpp
// area_generator/fine_area.h

Polygon2d generateFineArea(
    const std::vector<LineString2d>& road_edges,
    const std::vector<ConnectivityCurve>& conn_curves)
{
    // 1. 收集端点：连通曲线的进入/退出端点 + 道路边缘线端点
    std::vector<Vec2d> boundary_pts;
    for (const auto& e : road_edges)
        boundary_pts.insert(boundary_pts.end(),
                            e.points.begin(), e.points.end());

    // 2. 道路边缘线拓扑排序（首尾端点距离匹配，阈值 0.05m）
    auto ordered_edges = topologicalSortEdges(road_edges, /*snap_tol=*/0.05);

    // 3. 围合多边形：按 CCW 顺序连接排序后的边缘线端点
    Polygon2d result;
    for (const auto& edge : ordered_edges)
        for (const auto& pt : edge.points)
            result.outer.push_back(pt);

    // 4. 简单多边形校验
    if (!result.isSimple()) {
        // 降级：以所有端点做凸包
        result.outer = convexHull(boundary_pts);
    }

    return result;
}
```

### 9.4 增量更新（障碍物变化时）

```cpp
// 脏标记 + 影响域：障碍变化时仅重生成相交的连通关系曲线

struct IncrementalUpdater {
    void onObstacleChanged(const Obstacle& old_obs,
                           const Obstacle& new_obs,
                           IntersectionOutput& output,
                           const SDFField& sdf)
    {
        // 1. 计算影响域（变化障碍的 BBox 膨胀一定余量）
        BoundingBox2d dirty = computeInfluenceBBox(old_obs, new_obs,
                                                    /*margin=*/2.0);

        // 2. SDF 增量更新（仅重算 dirty 区域内的格子）
        sdf.updateRegion(dirty, /*all_obstacles=*/...);

        // 3. 标记与 dirty 区域相交的连通关系为"需重生成"
        for (auto& cc : output.connectivity_curves) {
            if (cc.curve && cc.curve->bbox().intersects(dirty))
                regenerateCurve(cc, sdf);
        }
    }
};
```

### 9.5 共享车道边线的弧长重参数化

```cpp
// lane_connector/lane_edge_generator.h

BezierCurve generateSharedEdge(
    const BezierCurve& lane_a_curve,     // 左侧车道中心线
    const BezierCurve& lane_b_curve,     // 右侧车道中心线
    const Vec2d& entry_edge_tangent,     // 从进入侧边线读取的切线方向
    const Vec2d& exit_edge_tangent)      // 从退出侧边线读取的切线方向
{
    // 1. 对两曲线做弧长重参数化（解决不等长曲线等参数采样的扭曲问题）
    auto a_rp = arcLengthReparametrize(lane_a_curve, /*samples=*/100);
    auto b_rp = arcLengthReparametrize(lane_b_curve, /*samples=*/100);

    // 2. 按弧长比例采样中间线
    int N = 20;
    std::vector<Vec2d> mid_pts(N);
    for (int i = 0; i < N; ++i) {
        double s = (double)i / (N-1);
        mid_pts[i] = 0.5 * (a_rp.evaluate(s) + b_rp.evaluate(s));
    }

    // 3. 强制端点切线 = 进入/退出侧边线的切线方向（G1 硬约束）
    //    而非从中间线差分估计（差分会受中间段形态影响）
    return fitBezierWithEndTangents(mid_pts,
                                    entry_edge_tangent,
                                    exit_edge_tangent);
}
```

---

## 10. 性能设计

### 10.1 关键路径性能估计

| 阶段 | 典型耗时（4向8车道路口）| 瓶颈说明 |
|------|----------------------|----------|
| SDF 构建（0.2m/30×30m） | ~80 ms | **热点**，每次全量重建代价高 |
| BFS 预检测（每条连通关系） | ~2 ms × N | 可以用路口级 BFS 复用 |
| L-BFGS 优化（每条曲线） | ~15 ms × N | **热点**，可并行化 |
| 同簇交叉检测（曲线对） | ~5 ms × 曲线对数 | BBox 快速排斥后精确检测 |
| 弹性带后处理（每条曲线） | ~3 ms × N | 仅对超阈值段执行 |
| **串行总计** | **~600 ms** | 约 32 条连通关系 |
| **4线程并行** | **~200 ms** | 同色组内并行 |

### 10.2 并行化策略

```cpp
// 使用 C++17 std::execution::par_unseq（避免 OpenMP 的平台兼容性问题）

// 同色组内并行（已确保组内无相互依赖）
std::for_each(
    std::execution::par_unseq,
    group.begin(), group.end(),
    [&](const ConnectivityId& cid) {
        // shared_sdf_ 只读，无锁
        // results 按索引写，无竞争
        results[cid] = generateSingleCurve(cid, shared_sdf_);
    });
```

### 10.3 SDF 多级缓存策略

| 层级 | 缓存粒度 | 有效条件 | 作用 |
|------|---------|---------|------|
| L1：路口级缓存 | 整个 SDF 栅格 | 障碍物不变 | 同一路口所有连通关系复用 |
| L2：增量更新 | dirty BBox 区域 | 障碍局部变化 | 仅重算影响区域内的格子 |
| L3：分辨率分层 | 粗 0.5m / 细 0.2m | 始终 | 预检测用粗粒度，优化用精细 |

### 10.4 同簇交叉检测的 BBox 快速排斥

```cpp
// 两曲线 BBox 不相交 → 肯定不交叉，跳过精确检测
// BBox 相交 → 才做细分树交叉检测（代价 O(n log n)）

bool quickRejectByBBox(const BezierCurve& a, const BezierCurve& b) {
    return !a.bbox().intersects(b.bbox()); // true = 可以跳过精确检测
}

// 精确检测：递归细分 + 凸包相交测试（de Casteljau + GEOS）
bool preciseIntersect(const BezierCurve& a, const BezierCurve& b,
                      double tol = 1e-4)
{
    if (quickRejectByBBox(a, b)) return false;
    // 递归细分至控制多边形尺度 < tol，做凸包相交测试
    return subdivisionIntersect(a, b, tol);
}
```

---

## 11. 项目文件结构

```
intersection_gen/
├── CMakeLists.txt                     # 根配置
│                                      # FetchContent 引入 Eigen、Clipper2、GEOS
│
├── src/
│   ├── CMakeLists.txt                 # 注册各子模块
│   │
│   ├── types.h                        # ★ 所有数据类型定义
│   │                                  # Lane, LaneGroup, LaneEdge, Connectivity,
│   │                                  # Obstacle, Boundary, StopLine, Crosswalk,
│   │                                  # IntersectionArea, ConnectivityCurve,
│   │                                  # IntersectionInput, IntersectionOutput
│   │
│   ├── intersection_generator.h/.cpp  # 顶层 Pipeline 编排入口
│   │                                  # 按序调用各阶段，管理整体状态
│   │
│   ├── curve/                         # 曲线基础模块
│   │   ├── bezier.h/.cpp              # 分段三次贝塞尔：evaluate/split/
│   │   │                              #   tangent/curvature/bbox/intersect
│   │   │                              #   自适应分段 adaptiveRefine()
│   │   ├── hermite_init.h/.cpp        # G1 埃尔米特初始解生成
│   │   │                              #   sdfMaxClearancePath()
│   │   │                              #   fitHermiteSpline()
│   │   │                              #   buildTwoSegmentUTurn()（反向切线场景）
│   │   └── curve_utils.h/.cpp         # 采样/弧长重参数化/曲率/
│   │                                  #   de Casteljau/中间线采样
│   │                                  #   elasticBandSmooth()（弹性带平滑）
│   │
│   ├── optimizer/                     # 优化求解模块
│   │   ├── sdf_field.h/.cpp           # SDF 栅格预计算（障碍膨胀+合并+建图）
│   │   │                              #   双线性插值 queryWithGrad()
│   │   │                              #   增量更新 updateRegion()
│   │   ├── penalty_cost.h/.cpp        # 统一罚函数（5+1 项）+ 解析梯度
│   │   │                              #   AdaptiveWeightUpdater
│   │   └── lbfgs_solver.h/.cpp        # L-BFGS 实现
│   │                                  #   冷启动 solve() / 热启动 solveWarm()
│   │
│   ├── constraints/                   # 约束检测与管理模块
│   │   ├── infeasibility_detector.h/.cpp  # 预检测（BFS/宽度/夹断）
│   │   │                                  #   applyFallback()（降级兜底）
│   │   │                                  #   tryRelaxFence()（围栏松弛）
│   │   ├── cluster_order.h/.cpp       # 同簇拓扑预排序 + 豁免判断（a1/a2）
│   │   │                              #   checkAndExemptObstacleCross()
│   │   ├── intersection_check.h/.cpp  # 贝塞尔曲线对交叉检测
│   │   │                              #   BBox 快速排斥 + 细分精确检测
│   │   └── fence_check.h/.cpp         # 围栏包含检测 + 边界非交检测
│   │
│   ├── lane_connector/                # 核心生成模块
│   │   ├── connectivity_generator.h/.cpp  # 连通曲线生成 Pipeline
│   │   │                                  # GlobalCoordinator（跨方向协调）
│   │   │                                  # TopologyValidator（前置校验）
│   │   │                                  # IncrementalUpdater（增量更新）
│   │   └── lane_edge_generator.h/.cpp     # 车道边线曲线生成
│   │                                      # 共享/各自边线判断
│   │                                      # 弧长重参数化中间线
│   │                                      # G1 端点切线拟合
│   │
│   └── area_generator/
│       └── fine_area.h/.cpp           # 精细路口面生成
│                                      # 边缘线拓扑排序
│                                      # 端点围合 + 自交校验 + 凸包兜底
│
├── third_party/                       # FetchContent 自动下载，不手动维护
│   └── (eigen / clipper2 / geos)
│
└── tests/
    ├── CMakeLists.txt
    ├── test_bezier.cpp                # 贝塞尔基础功能：G1 连续性/分裂/曲率
    ├── test_sdf.cpp                   # SDF 构建/查询/梯度数值验证
    ├── test_optimizer.cpp             # 单条曲线优化：约束满足验证
    ├── test_cluster.cpp               # 同簇非交约束：a1/a2 豁免
    ├── test_infeasibility.cpp         # 四类无解场景识别与降级
    ├── test_integration.cpp           # 端到端路口生成验证
    └── fixtures/                      # 测试用路口数据（JSON）
        ├── simple_4way.json           # 简单4向路口，无障碍
        ├── obstacle_center.json       # 路口中央有障碍
        ├── narrow_passage.json        # A 类：通道过窄
        ├── sandwich.json              # B 类：围栏障碍夹断
        └── blocked.json               # C 类：拓扑死锁
```

### CMakeLists.txt 关键配置

```cmake
cmake_minimum_required(VERSION 3.20)
project(intersection_gen LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

# Eigen（header-only）
FetchContent_Declare(eigen
    GIT_REPOSITORY https://gitlab.com/libeigen/eigen.git
    GIT_TAG        3.4.0)
FetchContent_MakeAvailable(eigen)

# Clipper2（MIT，多边形布尔运算）
FetchContent_Declare(clipper2
    GIT_REPOSITORY https://github.com/AngusJohnson/Clipper2.git
    GIT_TAG        Clipper2_1.3.0)
FetchContent_MakeAvailable(clipper2)

# GEOS（LGPL-2.1，空间查询/buffer膨胀）
# 注意：商业闭源项目须以动态链接方式使用
find_package(GEOS REQUIRED)  # 建议系统安装或 vcpkg 管理

# 执行策略（C++17 并行算法）
find_package(TBB REQUIRED)   # std::execution::par_unseq 后端

add_subdirectory(src)
add_subdirectory(tests)
```

---

## 12. 关键参数参考

### 12.1 优化参数

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `cell_size`（SDF 精度） | 0.2 m（优化）/ 0.5 m（预检测）| 精度与性能平衡 |
| `buffer_radius`（障碍膨胀）| 0.3 ~ 0.8 m（自适应） | 不超过通道半宽 × 80% |
| `kappa_max`（最大曲率）| 0.167 m⁻¹（主干路）/ 0.333 m⁻¹（支路） | 对应最小转弯半径 6m / 3m |
| `l_bfgs_max_iter` | 200 | 超过后触发降级检查 |
| `l_bfgs_history_size` | 10 | 内存与收敛速度平衡 |
| `adaptive_split_max_iter` | 4 | 最多 4 轮分裂，防止无限分裂 |
| `elastic_band_move_step` | 0.02 ~ 0.05 m | 过大会跳过障碍边界检测 |
| `elastic_band_max_iter` | 50 | 正常情形 30 轮内收敛 |

### 12.2 约束参数

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `obstacle_clearance`（避障安全距离） | 0.1 m | 曲线距膨胀后障碍边界的最小距离 |
| `obstacle_influence_radius`（a2 判据）| 1.5 m | 交叉点到障碍的距离阈值 |
| `bfs_min_clearance`（BFS 格子准入）| 0.3 m | 仅在此 SDF 值以上的格子扩展 |
| `corridor_width_safety_factor` | 1.2 | 通道宽度 = 车道宽之和 × 1.2 |
| `fence_max_expansion` | 1.5 m | B 类围栏松弛最大扩展量 |
| `crosswalk_angle_max` | 15° | 曲线穿越人行横道的最大偏角 |
| `bbox_snap_tolerance` | 0.05 m | 边缘线首尾端点匹配拓扑排序容差 |
| `cross_endpoint_tolerance` | 0.01 m | 端点共享不被误判为交叉的距离阈值 |

### 12.3 初始权重配置

| 权重 | 初始值 | 上限 | 说明 |
|------|--------|------|------|
| `w_smooth` | 1.0 | — | 曲率平方弧长积分 |
| `w_obstacle` | 10.0 | 160.0 | 避障优先级最高，初始即较大 |
| `w_boundary` | 8.0 | 128.0 | 边界非交 |
| `w_fence` | 5.0 | 80.0 | 围栏超出 |
| `w_cluster` | 3.0 | 48.0 | 同簇非交（可豁免，初始较小）|
| `w_crosswalk` | 0.5 | — | 人行横道软约束，不自动放大 |

---

*文档结束*

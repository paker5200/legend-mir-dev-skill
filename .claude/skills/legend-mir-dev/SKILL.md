---
name: legend-mir-dev
description: 传奇（Legend of Mir 2）单机/私服开发专用技能，覆盖GOM/GEE/HERO引擎服务端开发、客户端修改、NPC脚本、装备技能配置、版本制作全流程
---

# 传奇单机开发技能 (Legend of Mir 2 Private Server Development)

## 概述

本技能专为传奇单机/私服开发者设计，提供 GOM、GEE、HERO 三大主流引擎的服务端开发、客户端修改、版本制作的完整技术指导。

**研究来源**: 基于 2026-07-13 深度研究项目，从 25+ 个技术网站采集资料，经 108 个 agent 对抗验证后生成。

## 支持的引擎架构

### GOM 引擎 (GameOfMir / 91RC)
- **特点**: 驱动级反外挂、BDE+Access 数据库支持、PAK 配置方式
- **登录器**: PlugClient.ini 中 DriverMode 参数控制反外挂
- **适用**: 稳定可靠，适合中小型版本
- **文件结构**: `Mir200/Envir/Market_def/` 存放 NPC 脚本
- **关键文件**: `MerChant.txt`、`npc.txt`、`Magic.db`
- **官方文档**: https://dh.47gm.com/help/新GOM/webhelpindex.htm (628+ 索引条目)
- **地位**: 国内最大的传奇私服技术社区 91RC 维护的主流引擎

### GEE 引擎
- **特点**: MySQL 数据库支持、云端配置同步、SmartPatch 增量更新
- **登录器**: TCP 握手协议 0xA1/0xB1 指令
- **适用**: 大型版本，需要高并发和远程管理
- **文件结构**: `.mapidx` 索引文件自动生成
- **优势**: 外网 IP 自动读取，PAK 配置更灵活

### HERO 引擎
- **特点**: Hum.wil 资源文件要求、自定义技能支持
- **适用**: 英雄版本、变态版本、特色玩法
- **特殊**: 支持麻痹、冰冻、吸血、吸蓝等高级伤害类型

### Crystal 开源项目
- **GitHub**: https://github.com/Suprcode/Crystal
- **说明**: C# 重写的 Mir2 服务端 + 客户端架构
- **子项目**: Crystal.MapEditor (地图编辑器)、Crystal.Database (数据库管理)
- **注意**: 并非大多数私服基础（已被推翻的声明），GOM/GEE 才是实际主流

## 核心开发模块

### 1. 服务端配置

#### 目录结构
```
传奇服务端根目录/
├── GateServer/          # 网关服务器
├── LoginGate/           # 登录网关
├── LogServer/           # 日志服务器
├── Mir200/              # 主游戏服务
│   ├── Envir/           # 环境配置
│   │   ├── Market_def/  # NPC 脚本目录
│   │   ├── Maps/        # 地图数据
│   │   └── QuestDiary/  # 任务日记
│   ├── Log/             # 日志
│   ├── Data/            # 数据配置
│   └── DFiles/          # 道具定义
├── DBServer/            # 数据库服务
├── MapServer/           # 地图服务
└── Config/              # 全局配置
```

#### 配置文件修改
- `LoginGate/Config.txt` — 登录器配置、端口设置
- `GateServer/GateServer.txt` — 网关并发调优 (`MaxUser=5000`)
- `Mir200/Envir/MapInfo.txt` — 地图信息配置
- `Mir200/Data/ItemDef.txt` — 装备属性定义

### 2. NPC 脚本编写

#### 基础语法
```
; 条件判断与跳转
[@Label]       ; @标签定义段
goto @Label    ; 跳转到指定段

; 执行命令
#say           ; 设定对话文本
#act           ; 执行系统命令
close          ; 关闭对话框

; 逻辑判断
#if            ; 条件判断开始
#elself        ; 否则如果
#elsif         ; 否则如果
#endif          ; 条件判断结束

; 输入框函数
@@InPutString  ; 字符串输入（可选提示参数）
@@InPutInteger ; 数字输入（可选提示参数）
@@Question     ; 确认对话框

; 花括号属性（NPC 对话富文本）
{S=文本}       ; 显示字符串
{S=C}          ; 文字颜色 (0-255 或 #FF0000)
{S=CH}         ; 悬停颜色
{S=E}          ; 装备数据库 ID 显示（物品图片+提示）
{S=U}          ; 用户装备显示（含强化/极品属性）
{S=F}          ; 资源文件引用（如 Items.wil）
{S=I}          ; 图片索引
{S=H}          ; 高度
{S=W}          ; 宽度
{S=Hint}       ; 工具提示（支持编码）
{S=OX}/{S=OY}  ; 偏移像素
{S=X}/{S=Y}    ; 固定定位（left/top）

; 倒计时标记
<$Time:X$>     ; 消息中显示剩余秒数
<$HTime:X$>    ; 持续显示不计时，直到倒计时结束
; 配合: Player.SendCountDownMessage('第<$Time:300$>后可领取...', 0)

; 点击移动
ClickMove <X> <Y> <地图名称>
; NPC 中: <点击传送/@ClickMove(3,320,320)>
```

#### 变量系统
```
; 命名变量（P0-P9, D0-D9）
mov P0 10      ; 赋值
inc P0 1       ; 递增
sum P0 5       ; 累加链
movr P0 1 10   ; 随机赋值

; 逻辑变量 [n] (1-1024)
set [1] 1      ; 置为真
check [1]      ; 检查真假
reset [1]      ; 重置为假

; 预定义常量
<$USERNAME>    ; 玩家用户名
<$LEVEL>       ; 玩家等级
<$MAP>         ; 当前地图
```

#### NPC 脚本示例
```
;; 自动回城 NPC 示例
[@Start]
#ACT
MESSAGEBOX 欢迎来到XX传奇！\n请选择您的操作：
#SELECTOPT
1|返回主城 2|查看商店 3|退出 |10

[@ReturnCity]
#ACT
MOVE <角色名> 新手村 300 300
MESSAGEBOX 已返回新手村！

[@Shop]
#ACT
LOADITEMSHOP 商店ID
```

### 3. 装备与技能配置

#### 装备添加流程 (GOM 引擎 5 步法)
1. **编辑 ItemDef.txt** — 定义装备属性
   ```
   [剑类]
   #ITEMLOOK 武器 烈火剑法
   #SHORTNAME 屠龙刀
   #LONGNAME 屠龙刀
   #ANIM 0
   #DUR 40
   #REQLEVEL 40
   #REQJOB 战士
   #AC 10-30
   #MC 0-0
   #DC 10-30
   #SC 0-0
   ```

2. **添加素材文件** — 放入 `Data/Magic` 或 `Data/Items` 目录
3. **配置 PAK 文件** — 打包资源文件
4. **登录器配置** — 确保客户端能加载新素材
5. **测试验证** — 进入游戏检查属性

#### Stditem.db 装备数据库完整参数
```
idx/name/stdmode/shape/weight/looks/duramax
/ac-ac2/mac-mac2/dc-dc2/mc-mc2/sc-sc2
/need/needlevel
```

**特殊 shape 值:**
- 111 = 隐身戒指
- 113 = 麻痹戒指
- 114 = 复活戒指

#### 技能数据库 magicdb (16 字段)
```
MagID | MagName | EffectType | Effect | Spell | Power | MaxPower
| DefSpell | DefPower | DefMaxPower | job | NeedL1 | L1Train | Delay
| descr | MaxTrainLv
```

- **job**: 0=战士 1=法师 2=道士
- **Delay**: 冷却时间（毫秒）
- **自定义技能**: 支持麻痹/冰冻/吸血/吸蓝/降防/复合伤害

#### 套装属性配置
- **配置路径**: M2 Manager → 查看 → 列表信息二 → 套装属性
- **无需编写额外脚本即可触发**
- **触发事件**: `[@GroupItemOnX]` / `[@GroupItemOffX]` (X 为套装编号)
- **英雄对应**: `[@HeroGroupItemOnX]` / `[@HeroGroupItemOffX]`
- **性别分类**: `=0` 男性套装 / `=1` 女性套装

### 4. 客户端修改

#### 客户端识别矩阵
- **引擎指纹溯源**: Mir2.exe PE 头特征码偏移搜索
  - GOM: 含 `GOM!LoginServer` 字符串
  - Blue: 含 `.blue` 标识
  - Hero: 要求 `Hum.wil` 存在
- **资源文件拓扑**: 不同引擎的 WIL/WZL 文件结构差异
- **登录器协议**: TCP 握手指令分析
- **DLL 依赖链**: 检查动态链接库依赖

#### 技能素材修改
- 文件路径: `Data/Magic 数字.wzl`
- 支持自定义技能: 麻痹、冰冻、吸血、吸蓝、降防
- 修改方法: 替换素材文件 + 更新 magicdb 配置

### 5. 版本转换

#### HERO → GEE 引擎转换
1. 备份原始服务端数据
2. 导出 HERO 引擎配置表
3. 转换为 GEE 兼容格式
4. 重新导入数据库
5. 测试功能完整性

### 6. 登录器制作

#### 登录器配置要素
- **ServerList**: 多色支持（GOM 特有）
- **加密流程**: ServerList 加密算法
- **Windows 11 VBS 兼容性**: 驱动级反外挂适配
- **网关并发**: MaxUser 参数调优

## 常见问题排查

### 登录问题
- 检查 `LoginGate/Config.txt` 端口配置
- 验证防火墙规则
- 确认外网 IP 自动读取是否正常

### 数据库连接
- GOM: BDE/Access 驱动安装
- GEE: MySQL 连接字符串配置
- 检查 `DBServer` 服务状态

### 素材加载失败
- 确认 PAK 文件打包正确
- 检查客户端 `Data` 目录权限
- 验证登录器配置是否包含新素材

### NPC 不触发
- 检查 `MerChant.txt` 注册
- 验证 `Market_def/` 目录下脚本文件名
- 确认 NPC 坐标是否在有效范围内

## 开发工作流

### 从零开服流程
1. **准备服务端** — 下载引擎 + 基础配置
2. **配置数据库** — 创建账号表、角色表
3. **添加 NPC** — 新手引导、商店、传送
4. **配置装备** — ItemDef.txt + 素材文件
5. **制作登录器** — ServerList + 加密
6. **测试版本** — 功能完整性检查
7. **发布上线** — 网关配置 + 域名绑定

### 版本迭代流程
1. 需求分析 → 2. 技术评估 → 3. 配置修改 → 4. 素材制作 → 5. 本地测试 → 6. 灰度发布 → 7. 全量上线

## 参考资料

### 技术网站
- **91RC** (91rc.cn) — 国内最大传奇私服技术社区
- **RC 论坛** (rchome.cn) — 开发者交流社区
- **GM 之家** (gmzj.com) — 私服运营技术
- **非凡玩家** (fygamer.cn) — 原创技术文章
- **逍遥版本库** (xybbk.com) — 教程合集
- **RC 数据库** (rcdb.net) — 版本资源站
- **CSDN GOM 引擎专栏** — 二次开发教程
- **知乎传奇技术专栏** — 从零开服经验

### 关键技术文章
- [传奇技术全景拆解](https://77boss.com/thread-28342-1-1.html)
- [GOM vs GEE 引擎区别](https://blog.csdn.net/chiwang_andy/article/details/126846811)
- [客户端类型识别矩阵](https://fygamer.cn/game-bar/2026cqkhdlxzbdgmszbbsbjzyyqppszsc/)
- [登录器底层架构解析](https://www.rpcyzx.com/solutions/dlqlxdcjgjxyqjdst/)
- [NPC 对话编辑脚本命令](https://www.xybbk.com/thread-3853-1-1.html)
- [GEE 自定义属性说明书](https://www.347w.com/2045.html)
- [GEE 脚本代码命令详解](https://www.7bbz.com/technology/jishu/9582.html)
- [GOM 添加装备 5 步法](https://guhive.com/cq-sf/cqsfgomyqtjzbjcxsbkd5ghxbz/)
- [NPC 脚本从零入门](https://www.200bbk.com/thread-1672-1-1.html)
- [HERO 转 GEE 转换教程](https://www.gm88.net/thread-324787-1-1.html)
- [脚本命令详解](https://www.tayewan.com/article-12-1.html)
- [装备数据库 Stditem 详解](https://www.tayewan.com/article-4-1.html)
- [任务脚本制作方法](https://www.tayewan.com/article-540-1.html)

### 开源项目
- **Crystal** (github.com/Suprcode/Crystal) — Mir2 C# 重写开源服务端
  - 配套: Crystal.MapEditor、Crystal.Database
  - 1610+ Stars, 869+ Forks

## 使用建议

1. **新手入门**: 先从 GOM 引擎开始，资料最丰富，教程最多
2. **进阶开发**: 学习 GEE 引擎的 MySQL 支持和云端同步
3. **特色版本**: 使用 HERO 引擎实现英雄系统、变态玩法
4. **逆向研究**: 参考 Crystal 开源项目理解底层架构
5. **团队协作**: 建立标准化开发流程，避免配置冲突

## 注意事项

- 修改服务端前务必备份原始数据
- 装备/技能 ID 不要重复，避免冲突
- NPC 脚本注意转义字符处理
- 登录器加密需与引擎版本匹配
- Windows 11 用户注意 VBS 兼容性设置

## 验证声明

以下声明已被对抗验证确认:
- ✅ GOM 是传奇私服主流引擎之一
- ✅ NPC 脚本使用 @label/goto 跳转模型
- ✅ 套装属性通过 M2 Manager GUI 配置，无需额外脚本
- ✅ { } 花括号属性语法在 NPC 对话中控制富文本显示
- ✅ Crystal 包含独立地图编辑器和数据库管理子项目

以下声明已被推翻:
- ❌ Crystal 是大多数私服基础 → 实际 GOM/GEE 主导市场
- ❌ GOM 64 位多线程服务器端能力 → 实为客户端特性
- ❌ 变量仅限 P0-P9/D0-D9 → 现代引擎支持 SetVarInt 自定义命名
- ❌ 91M2 是独立引擎 → 不存在此引擎，属 GOM 功能
- ❌ magicdb 14 字段 → 实际 16 字段

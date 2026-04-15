# GHRC 2026 Baseline 项目架构图

## 1. 系统总架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#2d3748', 'primaryTextColor': '#fff', 'primaryBorderColor': '#4a5568', 'lineColor': '#718096', 'secondaryColor': '#4299e1', 'tertiaryColor': '#48bb78', 'background': '#1a202c', 'mainBkg': '#2d3748', 'nodeBorder': '#4a5568', 'clusterBkg': '#1e2a3a', 'clusterBorder': '#4299e1', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#2d3748'}}}%%

graph TB
    subgraph UserLayer["👤 用户交互层"]
        KB["⌨️ 键盘/ROS2/Pico VR<br/>遥操作输入"]
        CLI["🖥️ CLI 命令行<br/>control_robot.py / train.py"]
    end

    subgraph LeRobotLayer["🤖 LeRobot 框架层"]
        direction TB
        CU["control_utils.py<br/>控制循环 · 数据录制 · 策略推理"]
        MM["MobileManipulator<br/>Walker S2 机器人驱动<br/>物理回调 · 键盘映射 · 抓取控制"]
        RI["IsaacSimRobotInterface<br/>关节控制 · 相机采集 · 双臂IK调度"]
        DS["LeRobotDataset V2.1<br/>数据集管理 (Parquet + MP4)"]
        PF["Policy Factory<br/>策略工厂"]
    end

    subgraph PolicyLayer["🧠 策略网络层"]
        ACT["ACT<br/>Action Chunking Transformer<br/>VAE + Transformer Encoder/Decoder"]
        PI0["π₀<br/>Physical Intelligence<br/>PaliGemma VLM + Expert"]
    end

    subgraph SimCoreLayer["🔧 仿真核心层 (Ubtech_sim)"]
        direction TB
        SB["SceneBuilder<br/>场景构建与重置<br/>4种任务场景管理"]
        RA["RobotArticulation<br/>关节状态读取 · 4相机设置<br/>EMA平滑"]
        IK["DualArmIK<br/>Pinocchio 逆运动学求解器<br/>加权阻尼最小二乘 + 零空间优化"]
        CT["coordinate_utils<br/>世界坐标系 ↔ 机器人基座坐标系变换"]
        GP["grasp_planner<br/>自动抓取目标规划<br/>左/右臂选择"]
        CL["config_loader<br/>YAML任务配置加载"]
        DL["DataLogger<br/>CSV位姿日志 + HDF5相机日志"]
    end

    subgraph ConfigLayer["📋 配置层"]
        Y1["Part_Sorting.yaml<br/>任务1: 零件分拣"]
        Y2["Conveyor_Sorting.yaml<br/>任务2: 传送带分拣"]
        Y3["Foam_Inlaying.yaml<br/>任务3: 泡沫嵌入"]
        Y4["Packing_Box.yaml<br/>任务4: 纸箱折叠"]
    end

    subgraph SimEngine["⚙️ NVIDIA Isaac Sim 5.1"]
        PHYS["物理引擎 (PhysX)"]
        RENDER["渲染引擎 (RTX)"]
        USD["USD 场景管理"]
    end

    subgraph ExternalRes["📦 外部资源 (HuggingFace)"]
        ASSETS["challenge2026_assets<br/>USD场景 · URDF模型"]
        DATASET["challenge2026_dataset<br/>训练数据集"]
        CKPT["challenge2026_baseline<br/>预训练模型"]
    end

    KB -->|遥操作指令| MM
    CLI -->|启动参数| CU
    CLI -->|训练配置| PF

    CU -->|控制调度| MM
    CU -->|策略推理| PF
    MM -->|底层控制| RI
    RI -->|IK求解| IK
    RI -->|坐标变换| CT
    MM -->|场景构建| SB
    PF -->|实例化| ACT
    PF -->|实例化| PI0
    CU -->|数据读写| DS

    SB -->|加载USD| USD
    RA -->|关节读写| PHYS
    RI -->|关节动作| PHYS
    GP -->|抓取目标| RA

    CL -->|解析配置| SB
    CL -->|机器人参数| RA

    ASSETS -->|场景资源| USD
    DATASET -->|训练数据| DS
    CKPT -->|模型权重| PF

    classDef user fill:#5a67d8,stroke:#7f9cf5,color:#fff
    classDef lerobot fill:#2b6cb0,stroke:#63b3ed,color:#fff
    classDef policy fill:#9b2c2c,stroke:#fc8181,color:#fff
    classDef simcore fill:#276749,stroke:#68d391,color:#fff
    classDef config fill:#744210,stroke:#f6ad55,color:#fff
    classDef engine fill:#1a365d,stroke:#4299e1,color:#fff
    classDef external fill:#553c9a,stroke:#b794f4,color:#fff

    class KB,CLI user
    class CU,MM,RI,DS,PF lerobot
    class ACT,PI0 policy
    class SB,RA,IK,CT,GP,CL,DL simcore
    class Y1,Y2,Y3,Y4 config
    class PHYS,RENDER,USD engine
    class ASSETS,DATASET,CKPT external
```

---

## 2. 数据流水线

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#2d3748', 'primaryTextColor': '#fff', 'primaryBorderColor': '#4a5568', 'lineColor': '#718096', 'secondaryColor': '#4299e1', 'tertiaryColor': '#48bb78', 'background': '#1a202c', 'mainBkg': '#2d3748', 'nodeBorder': '#4a5568', 'clusterBkg': '#1e2a3a', 'clusterBorder': '#4299e1', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#2d3748'}}}%%

flowchart LR
    subgraph Pipeline ["完整的仿人机器人学习流水线"]
        direction LR

        subgraph S1 ["① 仿真环境"]
            A1["Isaac Sim 5.1<br/>物理仿真 + 渲染"]
            A2["Walker S2 双臂机器人<br/>14关节 + 4手指"]
            A3["4x RGB相机<br/>头部L/R + 腕部L/R"]
            A1 --- A2 --- A3
        end

        subgraph S2 ["② 遥操作 & 数据采集"]
            B1["键盘/ROS2<br/>遥操作"]
            B2["控制循环 30Hz<br/>采集观测+动作"]
            B3["LeRobotDataset V2.1<br/>视频 + 关节状态"]
            B1 --> B2 --> B3
        end

        subgraph S3 ["③ 策略训练"]
            C1["数据加载<br/>DataLoader"]
            C2["ACT / π₀ 模型<br/>模仿学习"]
            C3["模型检查点<br/>WandB日志"]
            C1 --> C2 --> C3
        end

        subgraph S4 ["④ 策略推理"]
            D1["加载模型<br/>检查点"]
            D2["观测 → 动作<br/>20维动作空间"]
            D3["闭环控制<br/>物理执行"]
            D1 --> D2 --> D3
        end
    end

    S1 -->|场景 + 机器人| S2
    S2 -->|数据集| S3
    S3 -->|训练模型| S4
    S4 -->|动作指令| S1

    classDef s1 fill:#2b6cb0,stroke:#63b3ed,color:#fff
    classDef s2 fill:#276749,stroke:#68d391,color:#fff
    classDef s3 fill:#9b2c2c,stroke:#fc8181,color:#fff
    classDef s4 fill:#553c9a,stroke:#b794f4,color:#fff

    class A1,A2,A3 s1
    class B1,B2,B3 s2
    class C1,C2,C3 s3
    class D1,D2,D3 s4
```

---

## 3. 模块依赖关系

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#2d3748', 'primaryTextColor': '#fff', 'primaryBorderColor': '#4a5568', 'lineColor': '#718096', 'secondaryColor': '#4299e1', 'tertiaryColor': '#48bb78', 'background': '#1a202c', 'mainBkg': '#2d3748', 'nodeBorder': '#4a5568', 'clusterBkg': '#1e2a3a', 'clusterBorder': '#4299e1', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#2d3748'}}}%%

graph TB
    subgraph EntryPoints ["入口"]
        E1["run.sh / Dockerfile<br/>容器启动"]
        E2["lerobot/scripts/<br/>control_robot.py"]
        E3["lerobot/scripts/<br/>train.py"]
        E4["Ubtech_sim/<br/>main.py<br/>独立仿真入口"]
    end

    subgraph CoreModules ["核心模块"]
        direction TB
        M1["MobileManipulator<br/>机器人主驱动<br/>~1592行"]
        M2["IsaacSimRobotInterface<br/>Isaac Sim底层接口"]
        M3["control_utils.py<br/>控制循环"]
        M4["SceneBuilder<br/>场景构建<br/>~1139行"]
        M5["DualArmIK<br/>Pinocchio IK"]
    end

    subgraph Policies ["策略模型"]
        P1["ACTPolicy<br/>Action Chunking"]
        P2["Pi0Policy<br/>Physical Intelligence"]
        P3["Policy Factory<br/>make_policy()"]
    end

    subgraph DataLayer ["数据层"]
        D1["LeRobotDataset V2.1<br/>Parquet + MP4"]
        D2["DataLogger<br/>CSV + HDF5"]
        D3["WalkerS2SimRobotConfig<br/>14关节 + 4相机"]
    end

    subgraph Tasks ["4个任务场景"]
        T1["Task 1<br/>零件分拣<br/>Part_Sorting"]
        T2["Task 2<br/>传送带分拣<br/>Conveyor_Sorting"]
        T3["Task 3<br/>泡沫嵌入<br/>Foam_Inlaying"]
        T4["Task 4<br/>纸箱折叠<br/>Packing_Box"]
    end

    E1 --> E2
    E2 --> M3
    E3 --> P3
    E3 --> D1
    E4 --> M4
    E4 --> M5

    M3 --> M1
    M1 --> M2
    M1 --> M4
    M2 --> M5
    M3 --> P3
    P3 --> P1
    P3 --> P2

    M2 --> D2
    M1 --> D3
    D1 --> P3

    M4 --> T1
    M4 --> T2
    M4 --> T3
    M4 --> T4

    classDef entry fill:#5a67d8,stroke:#7f9cf5,color:#fff
    classDef core fill:#2b6cb0,stroke:#63b3ed,color:#fff
    classDef policy fill:#9b2c2c,stroke:#fc8181,color:#fff
    classDef data fill:#744210,stroke:#f6ad55,color:#fff
    classDef task fill:#276749,stroke:#68d391,color:#fff

    class E1,E2,E3,E4 entry
    class M1,M2,M3,M4,M5 core
    class P1,P2,P3 policy
    class D1,D2,D3 data
    class T1,T2,T3,T4 task
```

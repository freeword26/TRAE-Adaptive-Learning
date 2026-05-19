// 永久保留 [KEEP]
# 系统经理协作系统

**创建时间**: 2026-02-21  
**版本**: 1.0.0  
**状态**: ✅ 已完成

---

## 📋 目录

1. [系统概述](#系统概述)
2. [核心功能](#核心功能)
3. [架构设计](#架构设计)
4. [使用指南](#使用指南)
5. [API文档](#api文档)
6. [配置说明](#配置说明)
7. [示例代码](#示例代码)

---

## 🎯 系统概述

系统经理协作系统是一个基于自适应学习的多Agent协作平台，实现了系统经理与其他Agents之间的自动化协作和迭代优化。

### 核心特性

- ✅ **9种协作模式**: PMO、DAG、SOP、EDA、黑板、行为树、合同网、元认知、技能树
- ✅ **OADI循环**: 观察-分析-决策-迭代的持续优化机制
- ✅ **自适应学习引擎**: KALI框架、苏格拉底方法、元学习/原子知识
- ✅ **消息传递系统**: 异步消息队列，支持优先级调度
- ✅ **冲突解决机制**: 自动检测和解决资源、任务、知识冲突
- ✅ **角色工作台迭代**: 自动触发和执行角色迭代

---

## 🔧 核心功能

### 1. 消息传递系统

```python
# 发送消息
system_manager.send_message(
    receiver_id="agent_lh_001",
    message_type=MessageType.TASK_ASSIGNMENT,
    content={
        "task_id": "task_001",
        "task_type": "vector_indexing",
        "parameters": {
            "data_source": "knowledge_base",
            "index_type": "faiss",
            "dimensions": 768
        }
    },
    priority="high"
)
```

### 2. OADI循环

```python
# 运行OADI循环
oadi_report = system_manager.oadi_cycle.run_cycle()
```

### 3. 协作模式切换

```python
# 切换协作模式
system_manager.collaboration_manager.switch_mode(CollaborationMode.DAG)
```

### 4. 自适应学习

```python
# 处理学习反馈
system_manager.adaptive_learning_engine.process_feedback(feedback_data)
```

---

## 🏗️ 架构设计

### 系统架构

```
┌─────────────────────────────────────────────────────────┐
│              系统经理 (System Manager)                │
│  ┌──────────────────────────────────────────────┐  │
│  │         消息队列 (Message Queue)            │  │
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │         OADI循环 (OADICycle)                │  │
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │      自适应学习引擎 (AdaptiveLearningEngine)  │  │
│  │  - KALI框架                                │  │
│  │  - 苏格拉底方法                            │  │
│  │  - 元学习/原子知识                          │  │
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │      协作管理器 (CollaborationManager)      │  │
│  │  - 9种协作模式                              │  │
│  │  - 冲突解决                                │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                            │
                            │ 消息传递
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼───────┐ ┌──────▼──────┐ ┌──────▼──────┐
│  Master       │ │  Math       │ │  Expert      │
│  Mentor       │ │  Professor  │ │  Biz Doctor  │
└───────────────┘ └─────────────┘ └─────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
┌───────────────────────────▼───────────────────────────┐
│  Learning Hacker │ Wen Shi Expert │ Other Agents       │
└───────────────────────────────────────────────────────┘
```

### 核心组件

#### 1. SystemManager (系统经理)
- **职责**: 全局协调和决策
- **功能**:
  - Agent注册和管理
  - 消息发送和接收
  - 系统状态监控
  - 任务分配和调度

#### 2. OADICycle (OADI循环)
- **职责**: 持续优化系统
- **阶段**:
  - Observe (观察): 收集系统状态数据
  - Analyze (分析): 分析性能趋势和问题
  - Decide (决策): 制定优化策略
  - Iterate (迭代): 执行改进措施

#### 3. AdaptiveLearningEngine (自适应学习引擎)
- **职责**: 实现自适应学习
- **组件**:
  - KALIFramework: 知识获取与整合
  - SocraticMethod: 苏格拉底方法学习
  - MetaAtomicEngine: 元学习/原子知识区分

#### 4. CollaborationManager (协作管理器)
- **职责**: 管理协作模式
- **功能**:
  - 9种协作模式管理
  - 模式动态切换
  - 冲突检测和解决

---

## 📖 使用指南

### 快速开始

#### 1. 创建系统经理

```python
from system_manager_collaboration_system import SystemManager, Agent, MessageType

# 创建系统经理
system_manager = SystemManager()
```

#### 2. 注册Agents

```python
# 注册Agents
agents = [
    Agent(
        agent_id="agent_mm_001",
        role_id="role_mm_001",
        role_name="Master Mentor",
        status="idle",
        capabilities=["质量检查", "知识验证", "经验总结"]
    ),
    Agent(
        agent_id="agent_lh_001",
        role_id="role_lh_001",
        role_name="Learning Hacker",
        status="idle",
        capabilities=["向量生成", "自动化脚本", "数据处理"]
    )
]

for agent in agents:
    system_manager.register_agent(agent)
```

#### 3. 启动系统

```python
# 启动系统经理
system_manager.start()
```

#### 4. 发送任务

```python
# 发送任务
system_manager.send_message(
    receiver_id="agent_lh_001",
    message_type=MessageType.TASK_ASSIGNMENT,
    content={
        "task_id": "task_001",
        "task_type": "vector_indexing",
        "parameters": {
            "data_source": "knowledge_base",
            "index_type": "faiss",
            "dimensions": 768
        }
    },
    priority="high"
)
```

#### 5. 运行OADI循环

```python
# 运行OADI循环
oadi_report = system_manager.oadi_cycle.run_cycle()
```

#### 6. 停止系统

```python
# 停止系统经理
system_manager.stop()
```

### 完整示例

```python
from system_manager_collaboration_system import (
    SystemManager, Agent, MessageType, CollaborationMode
)

def main():
    # 创建系统经理
    system_manager = SystemManager()
    
    # 注册Agents
    agents = [
        Agent(
            agent_id="agent_mm_001",
            role_id="role_mm_001",
            role_name="Master Mentor",
            status="idle",
            capabilities=["质量检查", "知识验证", "经验总结"]
        ),
        Agent(
            agent_id="agent_lh_001",
            role_id="role_lh_001",
            role_name="Learning Hacker",
            status="idle",
            capabilities=["向量生成", "自动化脚本", "数据处理"]
        )
    ]
    
    for agent in agents:
        system_manager.register_agent(agent)
    
    # 启动系统
    system_manager.start()
    
    # 发送任务
    system_manager.send_message(
        receiver_id="agent_lh_001",
        message_type=MessageType.TASK_ASSIGNMENT,
        content={
            "task_id": "task_001",
            "task_type": "vector_indexing",
            "parameters": {
                "data_source": "knowledge_base",
                "index_type": "faiss",
                "dimensions": 768
            }
        },
        priority="high"
    )
    
    # 切换协作模式
    system_manager.collaboration_manager.switch_mode(CollaborationMode.DAG)
    
    # 运行OADI循环
    oadi_report = system_manager.oadi_cycle.run_cycle()
    
    # 获取系统状态
    status = system_manager.get_system_status()
    print(status)
    
    # 停止系统
    system_manager.stop()

if __name__ == "__main__":
    main()
```

---

## 📚 API文档

### SystemManager

#### 方法

##### `register_agent(agent: Agent)`
注册Agent到系统经理。

**参数**:
- `agent` (Agent): Agent对象

**返回**: None

**示例**:
```python
agent = Agent(
    agent_id="agent_001",
    role_id="role_001",
    role_name="Role Name",
    status="idle",
    capabilities=["capability1", "capability2"]
)
system_manager.register_agent(agent)
```

##### `send_message(receiver_id: str, message_type: MessageType, content: Dict[str, Any], priority: str = "medium")`
发送消息给指定Agent。

**参数**:
- `receiver_id` (str): 接收者Agent ID
- `message_type` (MessageType): 消息类型
- `content` (Dict[str, Any]): 消息内容
- `priority` (str): 优先级 (high/medium/low)

**返回**: Message对象

**示例**:
```python
message = system_manager.send_message(
    receiver_id="agent_lh_001",
    message_type=MessageType.TASK_ASSIGNMENT,
    content={
        "task_id": "task_001",
        "task_type": "vector_indexing"
    },
    priority="high"
)
```

##### `get_system_status() -> Dict[str, Any]`
获取系统状态。

**返回**: 系统状态字典

**示例**:
```python
status = system_manager.get_system_status()
print(status)
```

##### `start()`
启动系统经理。

**返回**: None

**示例**:
```python
system_manager.start()
```

##### `stop()`
停止系统经理。

**返回**: None

**示例**:
```python
system_manager.stop()
```

### OADICycle

#### 方法

##### `observe() -> Dict[str, Any]`
观察阶段：收集系统状态数据。

**返回**: 观察数据字典

**示例**:
```python
observation = system_manager.oadi_cycle.observe()
```

##### `analyze(observation: Dict[str, Any]) -> Dict[str, Any]`
分析阶段：分析观察数据。

**参数**:
- `observation` (Dict[str, Any]): 观察数据

**返回**: 分析结果字典

**示例**:
```python
analysis = system_manager.oadi_cycle.analyze(observation)
```

##### `decide(analysis: Dict[str, Any]) -> Dict[str, Any]`
决策阶段：制定优化策略。

**参数**:
- `analysis` (Dict[str, Any]): 分析结果

**返回**: 决策字典

**示例**:
```python
decisions = system_manager.oadi_cycle.decide(analysis)
```

##### `iterate(decisions: Dict[str, Any]) -> Dict[str, Any]`
迭代阶段：执行改进措施。

**参数**:
- `decisions` (Dict[str, Any]): 决策字典

**返回**: 迭代结果字典

**示例**:
```python
iteration = system_manager.oadi_cycle.iterate(decisions)
```

##### `run_cycle() -> Dict[str, Any]`
运行完整的OADI循环。

**返回**: 循环报告字典

**示例**:
```python
report = system_manager.oadi_cycle.run_cycle()
```

### CollaborationManager

#### 方法

##### `switch_mode(mode: CollaborationMode)`
切换协作模式。

**参数**:
- `mode` (CollaborationMode): 协作模式

**返回**: None

**示例**:
```python
system_manager.collaboration_manager.switch_mode(CollaborationMode.DAG)
```

##### `resolve_conflict(conflict_id: str, conflict_type: str)`
解决冲突。

**参数**:
- `conflict_id` (str): 冲突ID
- `conflict_type` (str): 冲突类型 (resource/task/knowledge)

**返回**: None

**示例**:
```python
system_manager.collaboration_manager.resolve_conflict(
    conflict_id="conflict_001",
    conflict_type="resource"
)
```

### AdaptiveLearningEngine

#### 方法

##### `process_feedback(feedback_data: Dict[str, Any])`
处理学习反馈。

**参数**:
- `feedback_data` (Dict[str, Any]): 反馈数据

**返回**: None

**示例**:
```python
system_manager.adaptive_learning_engine.process_feedback({
    "type": "performance_improvement",
    "content": "性能提升了30%",
    "confidence": 0.9
})
```

---

## ⚙️ 配置说明

### 协作模式配置

#### PMO模式
```json
{
  "name": "PMO模式",
  "description": "基于PMO系统的项目管理模式",
  "agents": ["系统经理", "商业专家", "逻辑专家"],
  "configuration": {
    "project_database": "pmo_master.db",
    "task_tracking": true,
    "progress_reporting": true,
    "resource_management": true
  }
}
```

#### DAG模式
```json
{
  "name": "DAG模式",
  "description": "基于有向无环图的依赖管理",
  "agents": ["系统经理", "逻辑专家", "自动化黑客"],
  "configuration": {
    "dag_engine": "airflow",
    "max_parallel_tasks": 10,
    "retry_policy": "exponential_backoff"
  }
}
```

#### SOP模式
```json
{
  "name": "SOP模式",
  "description": "基于标准作业流程的执行模式",
  "agents": ["系统经理", "自动化黑客", "导师质检官"],
  "configuration": {
    "sop_repository": "sop_library",
    "enforcement_level": "strict",
    "checkpoint_interval": 10
  }
}
```

### 消息类型

| 消息类型 | 描述 | 优先级 |
|---------|------|--------|
| TASK_ASSIGNMENT | 任务分配 | high/medium/low |
| TASK_UPDATE | 任务更新 | medium/low |
| TASK_COMPLETION | 任务完成 | high |
| RESOURCE_REQUEST | 资源请求 | high |
| RESOURCE_ALLOCATION | 资源分配 | medium |
| CONFLICT_REPORT | 冲突报告 | high |
| CONFLICT_RESOLUTION | 冲突解决 | high |
| KNOWLEDGE_QUERY | 知识查询 | medium |
| KNOWLEDGE_UPDATE | 知识更新 | medium |
| LEARNING_FEEDBACK | 学习反馈 | medium |
| PERFORMANCE_REPORT | 性能报告 | low |

---

## 💡 示例代码

### 示例1: 基本任务分配

```python
from system_manager_collaboration_system import (
    SystemManager, Agent, MessageType
)

# 创建系统经理
system_manager = SystemManager()

# 注册Agent
agent = Agent(
    agent_id="agent_lh_001",
    role_id="role_lh_001",
    role_name="Learning Hacker",
    status="idle",
    capabilities=["向量生成", "自动化脚本"]
)
system_manager.register_agent(agent)

# 启动系统
system_manager.start()

# 发送任务
system_manager.send_message(
    receiver_id="agent_lh_001",
    message_type=MessageType.TASK_ASSIGNMENT,
    content={
        "task_id": "task_001",
        "task_type": "vector_indexing",
        "parameters": {
            "data_source": "knowledge_base",
            "index_type": "faiss"
        }
    },
    priority="high"
)

# 停止系统
system_manager.stop()
```

### 示例2: 协作模式切换

```python
from system_manager_collaboration_system import (
    SystemManager, Agent, CollaborationMode
)

# 创建系统经理
system_manager = SystemManager()

# 注册Agents
agents = [
    Agent(
        agent_id="agent_lh_001",
        role_id="role_lh_001",
        role_name="Learning Hacker",
        status="idle",
        capabilities=["向量生成", "自动化脚本"]
    ),
    Agent(
        agent_id="agent_mp_001",
        role_id="role_mp_001",
        role_name="Math Professor",
        status="idle",
        capabilities=["知识图谱", "逻辑推理"]
    )
]

for agent in agents:
    system_manager.register_agent(agent)

# 启动系统
system_manager.start()

# 切换到DAG模式
system_manager.collaboration_manager.switch_mode(CollaborationMode.DAG)

# 执行任务...

# 切换到黑板模式
system_manager.collaboration_manager.switch_mode(CollaborationMode.BLACKBOARD)

# 执行任务...

# 停止系统
system_manager.stop()
```

### 示例3: OADI循环

```python
from system_manager_collaboration_system import SystemManager, Agent

# 创建系统经理
system_manager = SystemManager()

# 注册Agents
agents = [
    Agent(
        agent_id="agent_lh_001",
        role_id="role_lh_001",
        role_name="Learning Hacker",
        status="idle",
        capabilities=["向量生成", "自动化脚本"]
    )
]

for agent in agents:
    system_manager.register_agent(agent)

# 启动系统
system_manager.start()

# 运行OADI循环
for i in range(5):
    print(f"\n=== OADI循环 {i+1} ===")
    report = system_manager.oadi_cycle.run_cycle()
    print(f"循环完成: {report['timestamp']}")

# 停止系统
system_manager.stop()
```

### 示例4: 自适应学习

```python
from system_manager_collaboration_system import SystemManager, Agent

# 创建系统经理
system_manager = SystemManager()

# 注册Agents
agents = [
    Agent(
        agent_id="agent_lh_001",
        role_id="role_lh_001",
        role_name="Learning Hacker",
        status="idle",
        capabilities=["向量生成", "自动化脚本"]
    )
]

for agent in agents:
    system_manager.register_agent(agent)

# 启动系统
system_manager.start()

# 处理学习反馈
feedback_data = {
    "type": "performance_improvement",
    "content": "向量索引性能提升了30%",
    "confidence": 0.9
}

system_manager.adaptive_learning_engine.process_feedback(feedback_data)

# 停止系统
system_manager.stop()
```

---

## 📊 系统监控

### 系统状态

```python
# 获取系统状态
status = system_manager.get_system_status()

# 输出状态
print(f"系统经理状态: {status['system_manager']['status']}")
print(f"Agent总数: {status['agents']['total']}")
print(f"活跃Agent: {status['agents']['active']}")
print(f"空闲Agent: {status['agents']['idle']}")
print(f"消息队列大小: {status['message_queue']['size']}")
print(f"当前协作模式: {status['collaboration_mode']}")
print(f"知识库总数: {status['knowledge_base']['total_knowledge']}")
```

### 性能监控

```python
# 添加性能数据
system_manager.oadi_cycle.add_performance_data({
    "agent_id": "agent_lh_001",
    "task_id": "task_001",
    "performance": {
        "execution_time": 120,
        "success_rate": 0.95,
        "resource_usage": 0.7
    }
})

# 运行OADI循环分析性能
report = system_manager.oadi_cycle.run_cycle()
```

---

## 🔍 故障排除

### 常见问题

#### 1. Agent未注册
**问题**: 发送消息时提示Agent不存在

**解决**: 确保Agent已注册到系统经理
```python
# 检查Agent是否已注册
if agent_id in system_manager.agents:
    # Agent已注册
    pass
else:
    # Agent未注册，需要先注册
    system_manager.register_agent(agent)
```

#### 2. 消息队列阻塞
**问题**: 消息队列过大，处理缓慢

**解决**: 检查消息处理线程是否正常运行
```python
# 检查消息队列大小
queue_size = system_manager.message_queue.size()
print(f"消息队列大小: {queue_size}")

# 如果队列过大，考虑增加处理线程或优化处理逻辑
```

#### 3. OADI循环卡住
**问题**: OADI循环无法完成

**解决**: 检查各阶段是否正常返回
```python
# 单独运行各阶段
observation = system_manager.oadi_cycle.observe()
analysis = system_manager.oadi_cycle.analyze(observation)
decisions = system_manager.oadi_cycle.decide(analysis)
iteration = system_manager.oadi_cycle.iterate(decisions)
```

---

## 📝 更新日志

### v1.0.0 (2026-02-21)
- ✅ 初始版本发布
- ✅ 实现消息传递系统
- ✅ 实现OADI循环
- ✅ 实现自适应学习引擎
- ✅ 实现9种协作模式
- ✅ 实现冲突解决机制

---

## 📞 支持

如有问题或建议，请联系系统经理。

---

**文档结束**

*本文档由系统经理自动生成，详细说明了系统经理协作系统的使用方法和API文档。*
## AI Native 企业批处理框架

1. AI Native
2. 企业场景批量处理
    1. 工作流编排
    2. 批量任务执行、监控、管理
    3. 自动监听新任务
    4. 数据统计
    5. 过程监控中间结果预览
6. 开发者插件生态

## 1. ezbat-core
1. Job（running workflow）
    1. task
    2. log
    3. preview
    4. task history 任务执行历史记录 
    5. 监听任务触发
2. workflow
    1. tools 的组合
    2. 可以自己组合 workflow 也可以从广场下载
3. tools
    1. 工具单元、可组合成 workflow
    2. 可以自己上传 tools 也可以从广场下载

![image](https://github.com/user-attachments/assets/706f04ed-4944-43f0-acd2-7eebaaece0da)

* **workflow** 应该作为类似于 https://www.cloudwego.io/zh/docs/eino/ 的编排工作流
    * tool call 应该作为工作流中可编排的节点 node
    * workflow 实例化为 task
    * node 实例化为 tool call
* **job** 则是一批工作流的处理、监听、监控、管理、统计...
    * job 不跟 workflow 固定绑定。也就是说，一个 job 里面可能根据 input 的不同使用不同的 workflow 实例化为 task

### 1.1 工作流引擎设计 ezbat-flow

* DAG
* 节点之间强数据类型校验
* Workflow 编译成 Runnable 
* 使用 `zod` 的 `Schema` 作为入参和出参校验

#### Node
```typescript
import { z } from "zod";

const citesSchema = z.array(z.string().min(2))
const weatherSchema = z.object({
  city: z.string().min(2),
  temperature: z.number().min(0),
  weather: z.string().min(2),
});

const getWeatherNode = new Node({
  name: "...",
  description: "...",
  inputSchema: citesSchema,
  outputSchema: weatherSchema,
  action: async (cities: string[]) => {
        ...
  }
})
```

上一个节点的类型输出必须和链接的下一个节点的输入类型一致。保持节点和节点之间的强一致性。这个通过每个节点定义的时候的 `inputSchema` 和 `outSchema` 来决定。

```typescript
const displayWeatherNode = new Node({
  name: "...",
  description: "...",
  inputSchema: weatherSchema,
  outputSchema: htmlSchema,
})
```

`schema` 作为节点之间的输入输出校验器，具备三个作用

* 工作流编译时，判断上一个节点的 outputSchema 和下一个节点的 inputSchema 是否一致判断来是否符合连接规范
* 工作流运行时，对输入输出参数进行参数校验
* 生成大模型调用工具（funtion call 或者 MCP）的参数文档

编译时的时候因为还没有实际参数，是直接通过 `schema` 对象是否同一个引用（`===`）来判断输出输出类型一致。所以不能通过重新同样的定义 `schema` 进行匹配，即使它们的校验规则相同，例如：

```typescript
const displayWeatherNode = new Node({
  name: "...",
  description: "...",
  inputSchema: z.object({
    city: z.string().min(2),
    temperature: z.number().min(0),
    weather: z.string().min(2),
  }), // 校验失败，即使它和 weatherSchema 规则相同
  outputSchema: htmlSchema,
})
```  

#### Workflow
...

### 1.2. 实体设计

1. Task
    1. input: json
    2. status: int
    3. output: json
    4. progress: int
2. Job
    1. workflow_id: string，js 模块的主入口路径

## 2. ezbat-client
1. Electron.js
2. 样式配置（主题风格）
3. i18n
4. 工作流、tools 广场

## 3. ezbat-server
1. 广场和插件下载
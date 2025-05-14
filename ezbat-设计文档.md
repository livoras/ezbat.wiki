## AI Native 企业批处理框架（ezbat）

1. AI Native
2. 企业场景批量处理
3. Tools 组合成工作流
4. 自动监听新任务
5. 开发者插件生态
6. 数据统计
7. 结果回写
8. 过程监控中间结果预览

## 1、ezbat-core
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

![image](https://github.com/user-attachments/assets/d6f679ad-7b26-401a-abd1-86341f6579e2)

### 1.1、实体设计

1. Workflow
2. Task
3. Job

## 2、ezbat-client
1. Electron.js
2. 样式配置（主题风格）
3. i18n
4. 工作流、tools 广场

## 3、ezbat-server
1. 广场和插件下载
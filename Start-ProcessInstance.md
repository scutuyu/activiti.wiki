# 启动流程实例
参数`testAssignee`是`bpmn`文件中`process`标签的`id`字段的值，如`<process id="testAssignee" .....></process>`
```
RuntimeService runtimeService = processEngine.getRuntimeService();
        ProcessInstance instance = runtimeService.startProcessInstanceByKey("testAssignee");
        printProcessInstance(instance);
```

# 启动流程实例成功后，数据库中有5张表被修改了
- act_ru_execution(正在执行的执行对象表）
- act_hi_procinst(流程实例表）
- act_ru_task（正在执行的任务表, 只有userTaskd节点才会在该表中存在记录）
- act_hi_taskinst（任务历史表，只有userTaskd节点才会在该表中存在记录）
- act_hi_actinst（所有活动节点的历史表）

# executionId和processInstanceId
- 如果是单例流程（没有分支和聚合），执行对象id和流程实例id相等
- 一个流程中流程实例只有一个，执行对象可以存在多个（如果存在分支和聚合）
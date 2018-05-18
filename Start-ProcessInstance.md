# 启动流程实例
参数`testAssignee`是`bpmn`文件中`process`标签的`id`字段的值，如`<process id="testAssignee" .....></process>`
```
RuntimeService runtimeService = processEngine.getRuntimeService();
        ProcessInstance instance = runtimeService.startProcessInstanceByKey("testAssignee");
        printProcessInstance(instance);
```
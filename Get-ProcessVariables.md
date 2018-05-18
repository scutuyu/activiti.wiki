# 获取流程变量
## 根据任务id获取流程变量
```
TaskService taskService = processEngine.getTaskService();
String taskId = "25005";
Map<String, Object> variablesLocal = taskService.getVariablesLocal(taskId);
```

## 根据执行id获取流程变量
```
RuntimeService runtimeService = processEngine.getRuntimeService();
String executionId = "25001";
Map<String, Object> map = runtimeService.getVariables(executionId);
```
# 完成任务

根据任务id完成任务
```
TaskService taskService = processEngine.getTaskService();
String taskId = "15002";
taskService.complete(taskId);
```
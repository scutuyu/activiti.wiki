# 查询任务
根据任务id查
```
TaskService taskService = processEngine.getTaskService();
Task task = taskService.createTaskQuery()
                .taskId("5001") 
                .singleResult();
```

根据流程实例id查
```
TaskService taskService = processEngine.getTaskService();
        Task task = taskService.createTaskQuery()
                .taskId(taskId)
                .processInstanceId("5201") 
                .singleResult();
```
....
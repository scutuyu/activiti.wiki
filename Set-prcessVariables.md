# 设置流程变量
## 启动流程实例时设置
```
RuntimeService runtimeService = processEngine.getRuntimeService();
Map<String, Object> map = new HashMap<>(1);
map.put("users", "tuyu,ty,scutuyu");
ProcessInstance instance = runtimeService.startProcessInstanceByKey("testCandidate", map);
```
## 通过执行id来设置
```
Map<String, Object> map = new HashMap<>();
map.put("name", "keen");
String executionId = "25001";
RuntimeService runtimeService = processEngine.getRuntimeService();
runtimeService.setVariables(executionId, map); 
```
## 通过任务id来设置
```
Map<String, Object> map = new HashMap<>();
map.put("name", "keen");
TaskService taskService = processEngine.getTaskService();
String taskId = "25005";
taskService.setVariablesLocal(taskId, map);
```
## 结束任务时设置
```
Map<String, Object> map = new HashMap<>();
map.put("name", "keen");
TaskService taskService = processEngine.getTaskService();
String taskId = "25005";
taskService.complete(taskId, map);
```
**setVariables方法可以替换为setVariable方法，区别是：前者保存单个变量，后者通过传入一个Map保存多个变量**

# 流程变量的作用
1. 用来传递业务参数
2. 指定连线完成任务（同意还是拒绝）
3. 动态指定任务的办理人

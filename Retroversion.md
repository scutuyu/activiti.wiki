# 不使用网关实现任务回退

bpmn文件部分源码如下：
```
  <process id="testRetroversion" name="测试回退且不使用网关" isExecutable="true">
    <startEvent id="startevent1" name="Start"></startEvent>
    <userTask id="usertask1" name="User Task"></userTask>
    <userTask id="usertask2" name="User Task"></userTask>
    <endEvent id="endevent1" name="End"></endEvent>
    <sequenceFlow id="flow1" name="同意" sourceRef="usertask2" targetRef="endevent1">
      <conditionExpression xsi:type="tFormalExpression"><![CDATA[${status=='ok'}]]></conditionExpression>
    </sequenceFlow>
    <sequenceFlow id="flow2" name="拒绝" sourceRef="usertask2" targetRef="usertask1">
      <conditionExpression xsi:type="tFormalExpression"><![CDATA[${status=='no'}]]></conditionExpression>
    </sequenceFlow>
    <sequenceFlow id="flow3" sourceRef="usertask1" targetRef="usertask2"></sequenceFlow>
    <sequenceFlow id="flow4" sourceRef="startevent1" targetRef="usertask1"></sequenceFlow>
  </process>
```
## 主要技巧
在连线上设置条件，如：
```
    <sequenceFlow id="flow2" name="拒绝" sourceRef="usertask2" targetRef="usertask1">
      <conditionExpression xsi:type="tFormalExpression"><![CDATA[${status=='no'}]]></conditionExpression>
    </sequenceFlow>
```
当流程变量，或者任务变量`status`的值是`no`时,流程就会顺着该连线的方向流转
那么在结束该任务的时候，需要设置流程变量或者任务变量`status`,以确定之后流程的流向，如下:
```
        Map<String, Object> map = new HashMap<>(1);
        map.put("status", "no");
        String taskId = "145002";
        TaskService taskService = processEngine.getTaskService();
        taskService.complete(taskId, map);
```
或者
```
        Map<String, Object> map = new HashMap<>(1);
        map.put("status", "yes");
        String taskId = "150002";
        TaskService taskService = processEngine.getTaskService();
        taskService.complete(taskId, map);
```
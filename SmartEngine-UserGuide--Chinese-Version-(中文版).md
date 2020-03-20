# Overview
SmartEngine 是一款业务治理和服务编排引擎。业务治理引擎专注于解决互联网场景下和传统工作流行业的流程相关问题，服务编排引擎专注于用统一的标准来解决复杂链路服务上的服务编排问题。

# Getting Started

在业务打算使用 SmartEngine 的时候，首先要考虑的是自己服务的业务场景。如果是新型互联网这种业务，举个例子，如果你的场景是典型编排各种服务，又或者是混杂简单的系统服务和消息交互服务，又或者你的流程场景对高并发和存储成本比较敏感。那么，我们建议你使用 Custom 模式。如果是传统 BPM 场景，比如说传统的请假，审批，会签场景，建议使用 DataBase 模式。

## 要求的软件

* JDK6+

## 前提知识
SmartEngine 的流程定义文件核心是基于BPMN的，所以这里简单介绍下常用的流程定义元素。
### BPMN

```
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns:smart="http://smartengine.org/schema/process" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             id="test"
 xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL" targetNamespace="Examples">

    <process id="test-exclusive" version="1.0.0">

        <startEvent id="theStart">
        </startEvent>

        <sequenceFlow id="flow1" sourceRef="theStart" targetRef="submitTask"/>

        <userTask id="submitTask" name="SubmitTask">
        </userTask>

        <sequenceFlow id="flowFromSubmitTask" sourceRef="submitTask" targetRef="auditTask"/>

        <userTask id="auditTask" name="AuditTask">
        </userTask>

        <sequenceFlow id="flowFromAuditTask" sourceRef="auditTask" targetRef="exclusiveGw1"/>


        <exclusiveGateway id="exclusiveGw1" name="Exclusive Gateway 1"/>

        <sequenceFlow id="flow2" sourceRef="exclusiveGw1"
                      targetRef="executeTask">
            <conditionExpression xsi:type="mvel">approve == 'agree'
            </conditionExpression>
        </sequenceFlow>

        <sequenceFlow id="flow3" sourceRef="exclusiveGw1"
                      targetRef="advancedAuditTask">
            <conditionExpression xsi:type="mvel">approve == 'upgrade'
            </conditionExpression>
        </sequenceFlow>


        <serviceTask id="executeTask" name="ExecuteTask"
                     smart:class="com.alibaba.simplest.bpm.util.AuditProcessServiceTaskDelegation">
        </serviceTask>


        <sequenceFlow id="flow5" sourceRef="executeTask" targetRef="theEnd"/>


        <userTask id="advancedAuditTask" name="AdvancedAuditTask">
        </userTask>

        <sequenceFlow id="flowFromAdvancedAuditTask" sourceRef="advancedAuditTask"
                      targetRef="exclusiveGw2"/>

        <exclusiveGateway id="exclusiveGw2" name="Exclusive Gateway 2"/>

        <sequenceFlow id="flow9" sourceRef="exclusiveGw2"
                      targetRef="executeTask">
            <conditionExpression type="mvel">approve == 'agree'
            </conditionExpression>
        </sequenceFlow>

        <sequenceFlow id="flow10" sourceRef="exclusiveGw2"
                      targetRef="theEnd">
            <conditionExpression type="mvel">approve == 'deny'
            </conditionExpression>
        </sequenceFlow>

        <endEvent id="theEnd"/>

    </process>

</definitions>
```

###流程定义解释说明

1. `id="test-exclusive" version="1.0.0"`,分别表示流程定义的id和版本。这两个字段唯一区分一个流程定义。
1. `process `,表示一个流程。
1. `startEvent`，表示流程开始节点。只允许有一个开始节点。
3. `endEvent `，表示流程结束节点。可以有多个结束节点。
4. `sequenceFlow `，表示环节流转关系。`sourceRef="theStart" targetRef="submitTask"` 分别表示起始节点和目标节点。该节点有个子节点，` <conditionExpression type="mvel">approve == 'agree'  </conditionExpression>`,这个片段很重要,用来描述流程流转的条件.`approve == 'upgrade'`使用的是MVEL表达式语法. 另外,还值得注意的是,在驱动流程运转时,需要传入正确的参数:`       approveFormRequest.put("approve", "agree");` .需要一一对应起来.
6. `exclusiveGateway `，表示互斥网关。该节点非常重要。用来区分流程节点的不同转向。
7. `userTask `，表示用户任务节点。该节点需要人工参与处理，并且通常需要在待办列表中展示。
2. ServiceTask:ServiceTask用来表示执行一个服务,所以他会有引擎默认的扩展:`smart:class="com.alibaba.smart.framework.example.AuditProcessServiceTaskDelegation"`. Client Developer使用时,可以自定义自己的业务实现类。这个类非常重要，通常你的业务核心逻辑都在这里。

### 补充说明
1. `ServiceTask` 自动执行服务调用，执行 smart:class 这个 delegation ， 节点不暂停，自动往下一个流转。
2. `ReceiveTask` 手动执行服务调用，执行 smart:class 这个 delegation ， 节点暂停，需要外部触发才往下一个节点流转。
3. `UserTask` 适用于传统的工作流场景，比如需要任务待办列表这种场景。 否则即使是人机交互场景，也建议使用 `ReceiveTask` 来代替他。
4. `CallActivity` 是子流程特性，需要指定子流程的 id 和 版本。 该特性属于实验特性。

### API DOC
1. 整体风格是类似CQRS(Command Query Responsibility Segregation)的,主要对外API见`api`模块下的两个package: `com.alibaba.smart.framework.engine.service.command` ,`com.alibaba.smart.framework.engine.service.query`
1. `SmartEngine` 是核心Facade类，所有流程引擎相关的服务都可以从该类中获取。
1. `ProcessEngineConfiguration` 是引擎初始化的配置类。这个类有几个重要的相关类，详细介绍如下：
   2. `InstanceAccessor`：获取业务对象。 该接口主要用于获取smart:class 这个属性的对象。
   3. `ExceptionProcessor`：异常处理。
   4. `TaskAssigneeDispatcher`：在传统工作流里面，需要设置任务的处理者时，则需要这个接口。
   5. `VariablePersister`: 支持自动存储 command 里面的 request 参数。支持黑名单。
   6. `MultiInstanceCounter`：主要用于会签场景。
   7. `IdGenerator`：强烈建议结合 distributed sequence 服务 来实现这个接口。
2. `RepositoryCommandService` :流程定义部署,目前主要支持从ClassPath下面加载以及直接部署字符串内容。
3. `RepositoryQueryService`: 查询内存中的流程定义。
3. `ProcessCommandService` : 流程实例管理服务，不包括流程实例启动，终止等等
4. `DeploymentCommandService`:将流程定义文件持久化到 数据库里面，并负责调用 RepositoryCommandService 完成解析。
4. `TaskCommandService` :主要负责人工任务处理服务。
5. `ExecutionCommandService` :驱动引擎流转服务。 该服务区别于 TaskCommandService，主要负责类似  ReceiveTask 这样暂停型的节点。
6. `TaskQueryService` 等:还有其他几个查询服务，不再一一赘述。

### 重要领域对象

0. 部署实例: `DeploymentInstance`，描述这个流程定义是谁发布的，当前处于什么状态。
1. 流程定义: `ProcessDefinition`, 描述一个流程有几个环节,之间的流转关系是什么样子的。
2. 流程实例: `ProcessInstance`,可以简单理解为我们常见的一个工单。
3. 活动实例: `ActivityInstance`,主要是描述流程在流转过程中轨迹。
4. 执行实例: `ExecutionInstance`,这个解释起来有点困难.主要用于`ReceiverTask`这种暂停型节点任务. 用来表示这种任务需要被处理的语义。
5. 任务实例: `TaskInstance`,用来表示人工任务处理的.可以理解为一个需要人工参与处理的环节。
6. 任务处理：`TaskAssigneeInstance`,用来表示当前任务共有几个处理者。通常在代办列表中用到此实体。
7. 变量实例：`VariableInstance`,用来存储流程实例上下文。

### 常见特性说明
0. Key Value & ExecutionListener(Event/Listener)  支持,完整实例查看代码里的`ExecutionListenerAndValueTest` 这个测试类。

```
<serviceTask id="pay" name="Pay" smart:class="com.alibaba.smart.framework.engine.test.delegation.Tracker">
            <extensionElements>
                <smart:value name="task2" value="Pay task"/>
                <smart:properties>
                    <smart:value name="from" value="koubei" />
                </smart:properties>
            </extensionElements>
 </serviceTask>

```

## Custom Pattern

### 添加POM依赖以及对应的 slf4j
```
<dependency>
    <groupId>com.alibaba.smart.framework</groupId>
    <artifactId>smart-engine-extension-storage-custom</artifactId>
    <version>2.0.4</version>
</dependency>
```

### 应用系统集成 SmartEgnine

下面4个代码片段：
1. `SmartEngineFactoryBean`：与 Spring集成，完成 SmartEgnine初始化；
2. `ApplicationContextUtil`：获取 smart:class;
3. `mockCreateOrder`：模拟启动流程实例，需要注意的是`PersisterSession.create()`和 `PersisterSession.destroySession() `必须在 try,finally块中使用。
4. `signal`:模拟驱动业务流程，需要注意的是`PersisterSession.create()`和 `PersisterSession.destroySession() `必须在 try,finally块中使用。

```
@Component
public class SmartEngineFactoryBean implements FactoryBean<SmartEngine>, InitializingBean {

    private SmartEngine smartEngine;

    private InstanceAccessor defaultInstanceAccessor = new DefaultInstanceAccessor();


    @Override
    public void afterPropertiesSet() throws Exception {
        ProcessEngineConfiguration processEngineConfiguration = new DefaultProcessEngineConfiguration();
        processEngineConfiguration.setInstanceAccessor(new CustomInstanceAccessor());
        processEngineConfiguration.setIdGenerator(new CustomIdGenerator());


        smartEngine = new DefaultSmartEngine();
        smartEngine.init(processEngineConfiguration);

        deployProcessDefinition();
    }

    private void deployProcessDefinition() {
        RepositoryCommandService repositoryCommandService = smartEngine
            .getRepositoryCommandService();

        PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
        try {
            Resource[] resources = resolver.getResources("classpath*:/smart-engine/*.xml");
            for (Resource resource : resources) {
                InputStream inputStream = resource.getInputStream();
                repositoryCommandService.deploy(inputStream);
                IOUtil.closeQuietly(inputStream);
            }
        } catch (Exception e) {
            throw new EngineException(e);
        }

    }

    private class CustomInstanceAccessor implements InstanceAccessor {

        @Override
        public Object access(String classNameOrBeanName) {
            try {
                Class clazz = ClassLoaderUtil.getContextClassLoader().loadClass(classNameOrBeanName);
                Object bean = ApplicationContextUtil.getBean(clazz);
                return bean;
            } catch (NoSuchBeanDefinitionException e) {
                Object bean = defaultInstanceAccessor.access(classNameOrBeanName);
                return bean;
            }catch (ClassNotFoundException e) {
               throw  new RuntimeException(e);
            }

        }
    }

    private class CustomIdGenerator implements IdGenerator {

        @Override
        public Long getId() {
            return AliPayIdGenerator.getId();
        }
    }

    @Override
    public SmartEngine getObject() throws Exception {
        return smartEngine;
    }

    @Override
    public Class<?> getObjectType() {
        return SmartEngine.class;
    }

    @Override
    public boolean isSingleton() {
        return true;
    }

}

@Service("springApplicationContextUtil")
public class ApplicationContextUtil implements ApplicationContextAware {

    private ApplicationContextUtil() {
    }

    private static ApplicationContext applicationContext;

   public static ApplicationContext getApplicationContext() {
       return applicationContext;
    }

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        ApplicationContextUtil.applicationContext = applicationContext;
    }

    public static Object getBean(String beanId) throws BeansException {
        return applicationContext.getBean(beanId);
    }


    public static Object getBean(Class clazz) throws BeansException {
        return applicationContext.getBean(clazz);
    }

    public static <T> T getBean(String name, Class<T> requiredType) throws BeansException {
        return applicationContext.getBean(name, requiredType);
    }
}

public  void mockCreateOrder(){

       try {
           PersisterSession.create();

       Map<String, Object> request = new HashMap<>();
       request.put(ProcessConstant.ENGINE_ACTION,"seller_create_trade");

       ProcessCommandService processCommandService = smartEngine.getProcessCommandService();
       ProcessInstance processInstance= processCommandService.start("trade-assurance","1.0.0",request);

       BusinessProcess  businessProcess = new BusinessProcess();
       businessProcess.setId(id);
       String serializedProcessInstance = InstanceSerializerFacade.serialize(processInstance);
       businessProcess.setSerializedProcessInstance(serializedProcessInstance);

       businessProcessService.addBusinessProcess(businessProcess);
       } finally {
           PersisterSession.destroySession();
       }
   }

   public void signal(Long businessInstanceId, String activityId,Map<String, Object>   map ){
       try {
           PersisterSession.create();

           ExecutionQueryService executionQueryService = smartEngine.getExecutionQueryService();
           ExecutionCommandService executionCommandService = smartEngine.getExecutionCommandService();

           BusinessProcess tradeProcess = businessProcessService.findById(businessInstanceId);
           ProcessInstance processInstance =  InstanceSerializerFacade.deserializeAll(tradeProcess.getSerializedProcessInstance());

           PersisterSession.currentSession().setProcessInstance(processInstance);

           List<ExecutionInstance>  executionInstanceList =executionQueryService.findActiveExecutionList(processInstance.getInstanceId());
           boolean found = false;
           if(!CollectionUtils.isEmpty(executionInstanceList)){
               for (ExecutionInstance executionInstance : executionInstanceList) {
                   if( executionInstance.getProcessDefinitionActivityId().equals(activityId)){
                       found = true;

                       ProcessInstance newProcessInstance = executionCommandService.signal(executionInstance.getInstanceId(),map);

                       BusinessProcess  businessProcess = new BusinessProcess();
                       String serializedProcessInstance = InstanceSerializerFacade.serialize(newProcessInstance);
                       businessProcess.setSerializedProcessInstance(serializedProcessInstance);

                       businessProcessService.updateBusinessProcess(businessProcess);

                   }
               }
               if(!found){
                   LOGGER.error("No active executionInstance found for businessInstanceId "+businessInstanceId +",activityId "+activityId);
               }

           }else{
               LOGGER.error("No active executionInstance found for businessInstanceId "+businessInstanceId +",activityId "+activityId);
           }

       } finally {
           PersisterSession.destroySession();
       }
   }
```

## 其他补充说明
1. 目前在 Custom 模式中，推荐使用一个扩展字段来存储流程实例的状态。默认情况下，这个格式是这样的
`v1|4333,abc:1.0.0,null,null,running|5033,null,WaitPayCallBackActivity,5133,true,|`。 这个字符串的顺序依次是：序列化协议版本号，分隔符，流程实例，流程定义 id 和 version，父流程实例 id，父流程实例的执行实例 id，流程状态，分割符，（注释：后面是环节信息，可以有多个，用|分开）,环节实例 id，环节实例 blockId(可忽略)，执行实例 id，执行实例状态，分隔符

## DataBase Pattern

### 添加POM依赖以及对应的 slf4j
```
<dependency>
    <groupId>com.alibaba.smart.framework</groupId>
    <artifactId>smart-engine-extension-storage-mysql</artifactId>
    <version>2.0.4</version>
</dependency>
```
### 建表语句
见引擎源码：https://github.com/alibaba/SmartEngine/tree/master/extension/storage/storage-mysql/src/main/resources/sql 中的 schema.sql

### 使用方式
使用上基本和 Custom 模式一致，但是不用关心在 try，finally 块中处理 session。

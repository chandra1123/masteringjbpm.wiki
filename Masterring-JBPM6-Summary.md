NOTE
The source code for the remote services project is hosted at https://github.com/droolsjbpm/droolsjbpm-integration/tree/master/kie-remote.

BPMN Constructs


Conformance Classes:
•	Process Modeling Conformance: BPMN core elements, process, collaboration and conversation diagrams, common executable.
•	Process Execution Conformance: operational semantics of BPMN
•	Choreography Modeling Conformance: BPMN core elements, collaboration and choreography diagrams.
Parameters, variables, and data
•	Parameters are data input coming from user through API.
•	Variables are objects living in the scope of a single process instance.
•	Global are static variables shared across different process instances for a single Kie working session.
•	Facts: Data that can be added to the Kie session, and then updated or removed. (Drools)

Variables and globals are accessed through context-type implicit references made available to the jBPM constructs at runtime:
•	ProcessContext (kcontext) – gives access to variables.
•	KieRuntime (kcontext.getKieRuntime) – gives access to globals and facts.

There are no implementation constraints on parameters, variables, and global class types apart from implementing the java.io.Serialization interface.

Sequence flow
Diamond shaped connector represents conditional sequence flow.
jBPM allows you to enable multiple outgoing conditional sequence flows from a task by setting the jbpm.enable.multi.con system property to true (default is false).

Gateways
Gateways are elements that allow you to create branches in your process.
conditional branching (inclusive and exclusive), forking, merging, and joining.

•	Fork (Split) – flow dividing into two or more paths that should execute in a logically parallel way.
•	Join (synchronization) – combining of two or more parallel paths.
•	Branch (Decision) – point where control flow can take one or more alternative paths
•	Merge – two or more alternative sequence flow pathjs are combined into a single sequence flow path.

Gateway Direction:
•	Unspecified
•	Mixed
•	Converging
•	Diverging

Parallel (AND) gateway
Conditional branching
Drools
Conditional branching based on Drools expressions works with facts but not with process variables.
we have to insert the process variable as a Drools fact, for example, given the process variable order:
kcontext.getKnowledgeRuntime().insert(order);

Exclusive (XOR) gateway
It is used to model a decision in the process. More than one path cannot be taken; the paths are mutually exclusive

Inclusive (OR) gateway
An inclusive gateway is a branching point of the business process. Unlike the exclusive gateway, an inclusive gateway may trigger more than one outgoing flow and execute them in parallel (such as the parallel gateway).

Event-based gateways
Event-based gateways are similar to exclusive gateways, but the gateway trigger is based on event occurrence instead of condition evaluation.

Instantiating gateway
The instantiating gateway is a specialized event-based gateway, which triggers the process instantiation as soon as an attached event is received.

Complex gateway


Events
BPMN 2.0 defines two main event categories
•	Catching: This event represents a pausing point in the process execution
•	Throwing: This event represents an action generating an event
Events are also categorized according to other criteria:
•	An event can appear at the beginning of a process (Start event), within a process (Intermediate event), or at the end of a process (End event) 
•	An event can be generic or one of the different predefined types: time-based, message-based, signal-based, rule-based, exception-based, and so on 
•	An event can be positioned within a sequence flow or attached at the boundary of an activity (Boundary event) 
•	An event can exit the current process execution or not 


Start events
Defines where and how the process is started.
•	None, Message, Timer, Escalation, Conditional, Error, Compensation, Signal

None Start event
only way to start the process is by invoking the startProcess method on a Kie session reference
ProcessInstance startProcess(String processId, Map<String, Object> parameters)

End events
The End events are meant to express the end of a process or subprocess, and they are always throwing events.
•	None, Message, Escalation, Error, Cancel, Compensation, Signal, Terminate
(None) End event
the engine just ends the current process instance sequence flow execution. If there are no more active sequence flows or nothing else to be performed (activities), the process instance is completed.

Terminate End event
brings the process instance to the Completed state; all pending tasks, active sequence flows, and subprocesses are aborted.

Boundary events
The boundary events are activated when the attached activity is started; in other words, they are bound to the activity instance life cycle. When the engine process execution path leaves the activity, all its attached boundary events are deactivated and their triggering is cancelled.

•	Conditional, Error, Escalation, Message, Signal, Timer


Signal events
A signal is a generic, simple form of communication, such as messages. We can use signals to synchronize and exchange information.
if a signal is caught, it is not consumed
If there are two active intermediate catching events firing on the same signal event name, both events are triggered, even if they are part of different process instances and definitions.
If the signal is sent and there are no catching signals registered for this event, the event is lost.

Scope
Signals can have visibility between different parts of the same process or broadcast processes (scope across all process instances), or targeted to a specific process instance.
(broader or narrower signal scope) can be affected by the runtime strategy chosen to create your Kie session

Signal ID and signal name tips

When creating the process definition from the Eclipse BPMN editor, the signal is assigned an internal ID of the form: Signal_{number}.
With a process generated from a jBPM Web console editor, the signal ID is equal to the name attribute;

Signal data mapping
Signals can carry optional object data; for each triggered catching signal, you can get this signal data and map it to a process variable.
By delivering data with your signals, you can update process variables, convey extra information, or change the process flow very easily.

Start Signal event
With a named Start Signal, we can programmatically start a process instance.
The signal can be fired from an existing process by using the intermediary signal throw event or through API (sendSignal method).
All process definitions that have a Signal Start event with the same name will be started.
You can have multiple Start Signal events in a single process definition

Intermediate Signal event
An Intermediate Catching Signal event catches signals sent from a throwing intermediate signal or through the API call (KieSession or ProcessInstance. sendSignal) and continues the process instance flow.

The catching signal has no incoming connections.

Boundary Signal event

End Signal event
This kind of signal event is sent at the completion of the process. It can be a handy way to track process instance completions across the system.


Message events
Message events reference a name and can optionally have a payload.
Unlike a signal, a message event is always targeted at a single catching message.
The name of the catch and throw messages must be exactly the same in order to make the message flow work properly.

Difference between signal and message:
•	Message is drawn linking sender to receiver. Signals are never directly connected on the diagram.
•	Messages should only be thrown/caught in the same process instance; there is no such limitation for signals
•	Messages work at the process instance scope only and are point-to-point links. A signal can travel from one process instance to many process instances (broadcast scope). 

Message data mapping

Start Message event
A Start Message event is used to start a process instance as a direct consequence of catching a message; a process can have multiple Message Start events.
When sending the message from the API (sendSignal), we have to prefix the message name with the Message- string.
Message Start events are supported only with top-level processes and not with embedded subprocesses.

Intermediate Message event
If a process is waiting for the message, it will either be paused until the message arrives or change the flow for exception handling. For using a throw message, there has to be a catch message event that catches the message. It can be a message intermediate event or a message start event.

Boundary Message event
End Message event
A message is sent to a specific process at the conclusion of a process.

jBPM throwing message implementation
SendMessageTaskHandler messagehandler = new SendMessageTaskHandler(); 
messagehandler.setKnowledgeRuntime(ksession); 
ksession.getWorkItemManager().registerWorkItemHandler("Send Task",messagehandler);

Timer events
Timer events are events that are triggered when a timer construct expression is met; the timer properties are as follows:
•	Time Duration
•	Timer Cycle
•	Timer Cycle Language – cron

Start Timer event
A Start Timer event is used to create a process instance at a given time. It can be used for processes that should start only once and for processes that should start at specific time intervals.

•	A subprocess cannot have a start timer event. 
•	A Start Timer event is registered as soon as the process is deployed. 
•	When a new version of a process with a Start Timer event is deployed, the job corresponding to the old timer will be removed.


Intermediate Timer event
This event is a catching event only. The timer value triggers the execution of the outgoing sequence flow. You can use the timer to insert a generic delay or a timed-out sequence flow execution

Boundary Timer event

Error events
Error events are used to model business exceptions

Boundary Error event
This boundary error event must be attached to an activity. As the error event triggers, the activity is always canceled and the error event's outgoing sequence flow is taken.
Error Start event
The Error Start event can only be used to trigger an Event Subprocess and cannot be used to start a process instance. This is a feature you could consider using when activating alternative subprocesses on error exceptions.

Error End event
When the process execution reaches an Error End event, the current path of execution is ended and an error event is thrown. This error is caught by a matching intermediate boundary Error event or a subprocess Start Error event. If no Error event is found, an exception is thrown.

Compensation
The compensation is the action of post-processing trying to remedy (not properly undoing or rolling-back) the effects produced by an action

We want to stress the fact that jBPM compensations are not a transactional feature or a try/catch error mechanism. The compensation is a BPM business feature, which models an activity as the compensating counterpart for an already completed activity.

Intermediate Compensation event
Boundary Compensation event

Compensating activity

Triggering compensations with signals
An implicit compensation triggers all of the compensation handlers for the process instance
ksession.signalEvent("Compensation", CompensationScope.IMPLICIT_COMPENSATION_PREFIX + "compensateorder", pi.getId());

The specific compensation triggers a specific compensation handler inside a process instance. You must pass the activity node ID attached to the boundary compensation event, along with the process instance ID:
ksession.signalEvent("Compensation", "_2", pi.getId());

End Compensation event

Multi-instance compensation
Compensation catching events attached to a multi-instance subprocess are not implemented.

Escalation
The presence of an escalation event indicates that there is a condition that requires the business process flow to be diverted to a different user group

You can partially overcome the lack of an escalation event with Deadlines and Notifications

Conditional events
Conditional events are a jBPM feature extension.

Activities
An activity is a unit of work that is executed within a business process; it can be atomic or non-atomic (Compound activity, Call activity, or Subprocess). Activities can be of the Task, Call activity, or Subprocess type.
Task
A task is the smallest atomic activity unit that can be included within a process.
Usually, the performer of the task can be an end user (called human) using a UI-based application, a participating external service, or a generic set of business statements. Tasks have their local scope and can accept input parameters from their container and return output parameters

User Task
Human tasks can transition to several different states and involve human stakeholders depending on the action taken on the task itself and the defined human roles.

Human roles
•	Task Initiator
•	Actual owner – The person who owns the tasks and is performing it. A task always has one actual owner.
•	Potential owners - Persons who are given a task so that they can claim and complete it. A potential owner can become the actual owner of a task by claiming it.
•	Excluded owners - Actors may not transition to be an actual or potential owner, and they may not reserve or start a task
•	Business administrators - Business administrators are able to perform the same operations as task users since they are always potential owners of every task. jBPM provides a default business administrator user (Administrator) and group (Administrators).
State transitions
 


Deadlines and escalations
Deadlines are physically stored in the DEADLINE table while notifications are stored in the NOTIFICATION set of tables.

Task reassignment
Task reassignment is a jBPM mechanism that lets you change a task ownership by setting specific rules, which are based on the task state transition and a deadline time expression,


Notifications
A notification is the action of alerting someone (actor, group) when a task deadline expires.
The default jBPM notification is e-mail based, and the default e-mail configuration is read from the userinfo.properties and email.properties files.

The BPMN XML task parameters are NotStartedNotify and NotCompletedNotify.

Delegation
Delegation is the process of setting a task's potential owners. The actual owners, potential owners, or business administrators can delegate a task to another user, adding this user to the potential owners (if he/she isn't already) and making the user the task owner.

Forward
Task forwarding is the process performed by a potential owner on an active task who replaces himself in the potential owner list, passing the task to another person.
The potential owner can only forward tasks when in the Ready state. If the task is in the Reserved or InProgress state, the task is transitioned to the Ready state again.

Suspend/resume
A task can be suspended in any of its active states (Ready, Reserved, or InProgress), transitioning it into the Suspended state.

Skip
A stakeholder working on a human task or a business administrator may decide that a task is no longer needed and hence, skip this task. This makes the task transition into the Obsolete state.
The task can only be skipped if this capability is specified during the task configuration (the skippable property).

Release
A task may be released by the current owner as a human task, making it available for other potential owners.
From active states that have an actual owner (Reserved or InProgress), a task can be released and transitioned into the Ready state. Task data associated with the task is kept unchanged.

Script Task
A Script task is an automatic activity. When a process execution arrives at the Script task, the corresponding script is executed.
All process variables that are accessible through the execution context (the kcontext variable) can be referenced within the script.

•	It is executed by the business process engine 
•	The script is defined in a language supported by the engine (Java or MVEL) 
•	The script task execution is always immediate 
•	 The script task transitions to the complete state after the script execution 

Service Task
The service task indicates the work that is to be automatically performed by a service provider.
Usually, all work that has to be executed outside the engine should be designed as a service task.

jBPM supports two types of service task implementations: plain Java class and Web service

The service task is backed by a WorkItemHandler implementation (org.jbpm.process.workitem.bpmn2.ServiceTaskHandler) registered with the name Service Task.

•	Synchronous
•	Asynchronous
•	Oneway

The Web service runtime leverages the "dynamic clients" features of the Apache CXF framework in order to generate Java classes at runtime.

A Service task can be really useful for rapid prototyping, but when it comes to complex external service integration, it falls short in meeting common development needs: multiple parameter passing, additional Web service configuration, and so on.

Rule Task
The (Business) Rule tasks let us execute rules and get output from the embedded rule engine (Drools).

Remember that process variables can be shared with the Rule tasks by using global variables or Drools session facts.

global StringBuffer newnote;
global com.packt.masterjbpm6.pizza.model.Order orderglobal;

rule "checkorder" ruleflow-group "masterRuleGroup"
when
$o: com.packt.masterjbpm6.pizza.model.Order (cost>100)
then
{
System.out.println ("checkorder triggered");
String desc="big order ! (cost="+$o.getCost()+")";
orderglobal.setNote("URGENT");
newnote.append (desc);
}
End

Send/Receive Task
Send/Receive tasks are general-purpose messaging tasks since they do not provide a default implementation. They are handled as workItem and it is up to the implementer to back them with a working implementation through the WorkItemHandler interface, registering it with the jBPM WorkItemManager.

Manual Task
A manual task defines a task that is to be performed externally to the engine. It is used to model work that is done by a stakeholder without interacting with the system; the engine does not know anything about the task, and it does not need to.

There is no UI interface or system available for the manual task completion. For the engine, a manual task is managed as a passthrough activity. It continues the process from the moment process execution arrives into it.

Ad hoc (Custom or None) Task
The custom task is an empty, generic, unspecialized unit of work. The implementer is requested to provide a WorkItemHandler implementation for the task and register it with WorkItemManager

Void registerWorkItemHandler(String workItemName, WorkItemHandler handler);

Async tasks

Call Activity Task
The call activity task is a general-purpose means to reuse existing, externally defined business constructs (process) simply by specifying their ID (the calledElement attribute of bpmn2:callActivity) or Name (calledElementByName).

Subprocess
A subprocess, as the name suggests, is a process that is included within another process. It can contain activities, events, gateways, and so on, which form a boxed process that is part of the enclosing process.

Using a subprocess does impose the following constraints: 
•	Sequence flow cannot cross subprocess boundaries 
•	Process variables must be mapped for input and/or output 

Ad hoc subprocess
Ad hoc subprocesses are commonly used when a number of tasks can be selected and performed in any order (because unspecified or unknown), and there is no execution dependency between them.

An ad hoc subprocess is represented as a subprocess with a tilde (˜) marker at the base.

Multiple instances
This construct can be used to create multiple instances of a reusable subprocess definition as well as an embedded subprocess.

Lanes
A lane is a partitioning box-shaped element used to group activities within the process definition.

Lanes can be used to visually point out different group task assignments.

jBPM will try to assign (making a task reserved for the user) all tasks within the same lane to the same user.

Data objects
Data objects are BPMN constructs that represent how data is required or produced by an activity. Data objects can have a direct association to one or more activity providing the input or the target output for that activity.

Summary

 
Chapter 6 Core Architecture


•	Core API
•	Runtime engine
•	Human Task service
•	Persistence and transaction
•	History logs

The KIE API
KieServices is a thread-safe singleton, which acts as a service factory. It gives high-level access to main KIE components and services.

KieServices ks = KieServices.Factory.get();

KieContainer – KIE modules and KieBase(s)
KieContainer kContainer = ks.getKieClasspathContainer();

KieContainer is able to load KieModule from a Maven repository, given its Maven GroupId-ArtifactId-Version (GAV);

KieBase (KnowledgeBase) is the building block of KieModule. The KieBase class works as the store for the KieModule knowledge definitions and serves as a dictionary for your KIE session.

KieBase is created by KieContainer and supports inheritance (inclusion) and multiple definitions:
•	Inclusion: All knowledge artifacts belonging to "included KieBase" are added to "including KieBase
•	Multiple definitions : Multiple KieBase (and KieSession) can be defined inside a single KieModule:



 

The KIE builder API
KnowledgeBuilder parses the knowledge source files (process bpmn files, Drools .drl rule, and so on), and turns them into KnowledgePackage that KnowledgeBase can use.

  
KieResources
The resource is a contract representation of a knowledge element (process, rule, and so on) or a resource that indirectly can be used to load a Kie module (for example: a path to kmodule.xml).

KieModule
KieModule is a container of all the resources needed to define a set of KieBase classes.

•	pom.xml defining the KieModule Maven GAV 
•	kmodule.xml declaring KieBase, KieSession, and their properties 
•	knowledge artifacts 

KieModule tracks the module dependencies from other Kie modules and from other plain JAR archives thanks to the pom.xml file.

KieBuilder
KieBuilder allows you to build KieModule by adding resources and configuration files through a set of model classes (metamodels), which represent the key KieModule components
•	KieModuleModel: A KieModule abstraction 
•	KieBaseModel: A KieBase abstraction 
•	KieSessionModel: A KieSession abstraction 

 

Programmatically creating KieModule means you have to create the object in a file-oriented way, for example

Repositories and scanners
Maven repositories, as we already pointed out, are an important piece of the new Kie architecture: the repository service allows you to manage module installation and dependency resolution with the internal KIE repository:


KieScanner
KieScanner is a monitor for Maven repositories (both local and remote) used for automatically detecting whether there are updated releases for a given KieModule: in case, a new deployed artifact for the module is found, the scanner updates KieContainer to reflect the changed definitions (KieBase, KieSession, and so on).

KieLoggers
The KieLoggers factory allows you to create audit loggers that produce log traces of all the events occurring during the execution of a specific KIE session.

•	File Based Logger
•	Console based logger
•	Threaded logger

 



KieStoreServices
org.kie.api.persistence.jpa.KieStoreServices is an interface that defines the contract for the KIE session persistence service.

RuntimeManager service and the engine
RuntimeManager has been introduced to simplify the configuration of KieBase (KnowledgeBase) and KieSession (KnowledgeSession). Its main duty is to manage and create instances of RuntimeEngine according to predefined strategies

RuntimeEngine
•	KieSession
•	TaskService
•	AuditService

RunTimeManager
•	Scheduler Service
•	TimerService
•	WorkItemHandlers
•	Global Variables
•	Event Listeners

Runtime strategy
•	Singleton
•	PerProcessInstance
•	PerRequest
Choosing the right strategy
Singleton	PerProcessInstance	PerRequest
Single thread safe session	Isolated session working memories	Stateless
Performance issues in highly concurrent environment	Low resource contention	
Allows for all jBPM sharing capabilities	Good for short-lived processes in a highly concurrent system	

The RuntimeEnvironment class
Encapsulates the environment configuration required by RuntimeManager.
we instantiate it by using the RuntimeEnvironmentBuilder helper
// preconfigured environment with disabled persistence 
RuntimeEnvironmentBuilder builder=RuntimeEnvironmentBuilder.Factory.get().newDefaultInMemoryBuilder(); 
// with enabled persistence: emf is your EntityManagerFactory 
RuntimeEnvironmentBuilder.Factory.get().newDefaultBuilder().entityManagerFactory(emf).persistence(true);
RuntimeEnvironmentBuilderFactory – helper methods to create preconfigured specialized RuntimeEnvironmentBuilder.
 

Runtime Context
•	EmptyContext – used with Singleton or PerRequest RuntimeManager.
•	CorrelationKeyContext – Used with PerProcessInstance RuntimeManager to find RuntimeEngine by using a process instance correlation key.
•	ProcessInstanceIdContext – Used with PerProcessInstance RuntimeManager to find RuntimeEngine by using a process instance ID.
To avoid resource leakage, it is strongly recommended to dispose RuntimeManager at the end of a work session, for example:

KieSession
KieSession is a stateful session that maintains its conversational state with the engine, across multiple interactions.
•	In-memory session – all data related ot session and the engine status is kept in memory and lost on engine restart
•	JTA session – Session persisted through a JPA EntityManager and a JTA transaction manager

Stateless KieSession
The stateless KIE session is a wrapper to a stateful session, which the runtime creates and disposes for the duration of a single command execution so that it does not maintain a conversational state and cannot persist.

Globals
Globals are shared across all processes and rule instances.

 

The CommandExecutor interface
All KIE sessions (both stateless and stateful) implement the CommandExecutor interface,

Batch execution
Event listeners
•	ProcessEventListener – related to process instance execution
•	RuleRuntimeEventListener – events related to facts
•	AgendaEventListener – events related to Drools Agenda. Agenda is a Drools component that keeps track of rule activations (rule matching) and rule action execution.
Channels
Channels are communication hoses that can be established between your jBPM application and the engine, through your KIE working session
Their main purpose is to allow sending objects from the session working memory to a generic external process or function.

Human Task service
•	LocalTaskServiceFactory:

CommandService

CommandBasedTaskService: 

SynchronizedTaskService:  Created using Singleton Strategy.

TaskCommand and UserGroupCallback
All task commands inherit from the UserGroupCallbackTaskCommand class

The TaskContext command
•	Instance Service
•	Query Service
•	Content Service
•	Deadline service
•	Attachment service
•	Admin service

Transactions and interceptors

Notification service
The TaskFluent class
The WS-HumanTask specification defines the role of the administrator as the one who can manage the life cycle of the task, even though he might not be enlisted among the task potential owners. 

Audit and history logs

AuditLoggerFactory

The KIE auditing strategies are as follows
•	KIE_SESSION: default. Entity manager used only with session
•	STANDALONE_LOCAL: entity manager used outside KieSession
•	STANDALONE_JTA: same as previous, but uses JNDI to resolve transactrion (application servers only)
 



Custom logger
To implement custom logging of audit events, you have to extend the AbstractAuditLogger class or provide a new implementation for the ProcessEventListener interface.

The supported audit events are as follows: 
Process: 
BEFORE_START_EVENT_TYPE = 0; 
AFTER_START_EVENT_TYPE = 1; 
BEFORE_COMPLETE_EVENT_TYPE = 2; 
AFTER_COMPLETE_EVENT_TYPE = 3; 
Nodes: 
BEFORE_NODE_ENTER_EVENT_TYPE = 4; 
AFTER_NODE_ENTER_EVENT_TYPE = 5; 
BEFORE_NODE_LEFT_EVENT_TYPE = 6; 
AFTER_NODE_LEFT_EVENT_TYPE = 7; 
Variables: 
BEFORE_VAR_CHANGE_EVENT_TYPE = 8; 
AFTER_VAR_CHANGE_EVENT_TYPE = 9;

Persistence and transactions
Local transactions with Bitronix
Bitronix is an open source Transaction Manager framework; it supports JTA API and the Extended Architecture (XA) protocol

Managing transactions

Locking
Default locking scheme is optimistic

If you need to switch to a pessimistic locking mode, set the following parameter to TRUE in your org.kie. api.runtime.Environment instance: 
EnvironmentName.USE_PESSIMISTIC_LOCKING


 
Chapter 7. Customizing and Extending jBPM

Custom process nodes
These kinds of extensible task nodes are often called custom workitems, and the implementing classes that perform the horse work behind the process curtains are called workitem handlers.

Workitem and handlers
jBPM defines a work item as a unit of work that is defined inside the scope of a process but can be executed outside the engine; in particular: 
•	It accepts a set of parameters 
•	It performs some action 
•	It optionally returns a result 

 
Life cycle
The workitem state transitions are as follows: ACTIVE, PENDING, COMPLETED, and ABORTED.

Cacheable and closeable interfaces
Handlers in action
Direct handler registration
// register MyWorkItemHandler for all ad hoc(None) task 
ksession.getWorkItemManager().registerWorkItemHandler("task", new MyWorkItemHandler());

Declarative kmodule.xml handler configuration
<kbase name="kbase" > 
<ksession name="ksession"> 
  <workItemHandlers> 
    <workItemHandler name="pizzatweet" type="com.packt.masterjbpm6.pizzahandlers.PizzaTweetHandler" 
  </workItemHandlers> 
</ksession>

Handler configuration file
 [ 
"Log": new org.jbpm.process.instance.impl.demo.SystemOutWorkItemHandler(), 
"WebService": new org.jbpm.process.workitem.webservice.WebServiceWorkItemHandler(kse ssion), 
"Rest": new org.jbpm.process.workitem.rest.RESTWorkItemHandler(), 
"Service Task" : new org.jbpm.process.workitem.bpmn2.ServiceTaskHandler(ksession) 
]

jbpm-console.war\WEB-INF\classes\META-INF\ CustomWorkItemHandlers.conf
drools.workItemHandlers = CustomWorkItemHandlers.conf

The .conf file is searched in the META-INF/ classpath or in the user.home system folder.

The property supports multiple space-separated entries such as the following: 
addConfiguration("drools.workItemHandlers", "MyWorkItemHandlers.conf OtherWorkItemHandlers.conf"); 

Handler definition file
workitem definition file (having the .WID extension)
Here, you define your custom node properties and the workitem abstract definitions: name (used as the key for the handler), its parameters (input), result parameters (output), displayName (the label used for the node), and node icon resource.

[ 
[ 
"name" : "pizzatweet", 
"parameters" : [ 
    "tweetMsg": new StringDataType (), 
    "tweetTags" : new ListDataType (), 
    "tweetOrder" : new ObjectDataType ("com.packt.masterjbpm6.pizza.model.Order") 
], 
"results" : ["details" : new ObjectDataType("java.util.Map"), 
"tweetOK": new BooleanDataType() 
], 
"displayName" : "Pizza Tweet", 
"icon" : "../../../global/defaultservicenodeicon.png" 
]
The "parameters" and "results" attributes are maps of typed parameters (name-type pairs). 
•	parameters: Defines the set of input parameters of the workitem 
•	results: Defines the set of output parameters 

The types allowed for the parameters are the ones supported by the Drool core type classes:
•	StringDataType
•	IntegerDataType
•	FloatDataType
•	BooleanDataType
•	EnumDataType
•	ObjectDataType
•	ListDataType,
•	UndefinedDataType 
Workitem handler implementation
Your handler must implement the org.kie.api.runtime.process. WorkItemHandler interface or extend the AbstractWorkItemHandler abstract class.

Handling input parameters
The handler can read the input parameters with the WorkItem.getParameter (String name) method

Returning results to the process
The handler return object ("results") is defined as a collection of parameters.

The PizzaTweet example
The main project (the pizzatweet KIE module) contains the process definition and the WID file, and it depends on custom types that are defined in the pizzamodel project (a plain utility JAR).
The main project (the KIE module)
The main project depends on the two supplier projects: pizzamodel and pizzahandlers.
Since these two projects are not KIE modules and do not need additional processing by the KIE runtime (they do not contain jBPM resources), we have set their Maven dependency scope to provided

The KIE plugin for Maven (kie-maven-plugin) is the preferred way to build a KIE module.
<build> 
<plugins> 
<plugin> 
<groupId>org.kie</groupId> 
<artifactId>kie-maven-plugin</artifactId> 
<version>6.2.0.Final</version> 
<extensions>true</extensions> 
</plugin> 
</plugins>

Process and task parameter mappings
Handler project (pizzahandlers)
This project contains the handler implementation (the PizzaTweetHandler class) only, the one responsible for sending the tweet.
Model project (pizzamodel)
The model project defines Java types for the process definition variables and the handler project parameters
IDE customization
we have to create a workitem handler file. We create the WEB-INF\classes\META-INF\PACKTworkItemHandlers. conf file (in the jbpm-console deployment folder) and add the following content:

[ 
"pizzatweet": new com.packt.masterjbpm6.pizzahandlers.PizzaTweetHandler(ksession) 
]
we edit the WEB-INF\classes\META-INF\drools.session.conf file by adding our custom handler .conf filename to the drools.workItemHandlers property.
Copy the installed pizzahandlers-1.0.0-SNAPSHOT.jar and pizzamodel- 1.0.0-SNAPSHOT.jar files to the jBPM console's WEB-INF\lib folder. This makes both the custom java types and the handler class available to the Kie console (a jBoss restart is required). 

Console test run
before leaving the console, let's check whether the process can successfully deploy without issues. Go to the pizzatweet project from the Tools/Project Details view and issue build & deploy. The process definition is registered with the runtime, and we should see it from the Process Management/Process Definitions tab.

Standalone test run

Service repository
jBPM gives us the ability to add any handler to a public service repository

http://people.redhat.com/kverlaen/repository/
http://docs.jboss.org/jbpm/v6.2/repository/

The service repository is accessible through the Connect to a service repository button in the business process editor
Custom service repository
A service repository is basically a folder structure containing handlers.

jBPM identity management
KIE workbench features JAAS-based user authentication and RBAC for the UI functionalities by means of the user.properties and roles.properties files.

TaskService and the human task management of users and groups with respect to task operations are delegated to a custom implementation of the UserGroupCallback interface
jBPM provides a set of ready-to-use, configurable UserGroupCallback implementation
•	DBUserGroupCallbackImpl
•	LDAPUserGroupCallbackImpl
•	MvelUserGroupCallbackImpl
•	JAAUserGroupCallbackImpl

 


User callback configuration

jBPM serialization
BPM serialization layer utilizes the Google Protobuf framework, a protocol, which, in the first instance, was used for RPC.

Marshalling

Persisting variables
JPAPlaceholderResolverStrategy

Strategies
During marshalling, in fact, jBPM delegates the serialization of process and task variables to strategy classes; jBPM ships with some ready-to-use strategies:
•	org.drools.core.marshalling.impl.SerializablePlaceholderResolverStrategy: Java serialization (default)
•	org.drools.persistence.jpa.marshaller.JPAPlaceholderResolverStrategy: JPA-persistent store
•	org.jbpm.document.marshalling.DocumentMarshallingStrategy: manages marhalling for parameters of document type.

jBPM supports multiple strategies at once; it invokes them sequentially (a chain of responsibility patterns)

Each strategy (ObjectMarshallingStrategy) must specify the objects that it handles (the accept method) and provide the marshal and unmarshal methods (see the class diagram ahead).

Configuring a marshalling strategy
 

Persisting variables

Summary
jBPM is open and configurable software.
•	Domain process
•	Custom bpmn nodes
•	Custom persistence for process and task variables
•	Human authorization based on custom implementation or legacy systems 











Security
jBPM supports non-repudiation by audit logging	for all runtime changes.
Non-repudiation assures that a user cannot deny performing an action or operation in the system

Securing the access of application assets.
Java Authentication and Authorization Service (JAAS), for providing application security

Authentication is done for the users logging in through the workbench, and for making changes to the repository through Eclipse, the users have to use SSH.

The workbench user management supports the following roles:
Admin: The role that has full access rights.
Analyst: The role that can do the modeling and is associated with a business analyst for creating processes, rules, entities, forms, and so on
Developer: The role that carries the baton of the process artifacts from the business analyst and develops fully executable code with back-end services and handlers
Business User: The role that performs operation management. End user of the application.
View only user: The role that can view the statistics of processes and their performance and is the primary user of the statistics dashboard.


Securing the process runtime
ACCESS SECURITY SPECIFIC TO HUMAN TASKS
Apart from the process management access, inside each process definition, each human task is assigned to a user or a role (group).

In an environment using the whole jBPM suite of software, including the process modeler, we can drive this by adding more roles or groups to the system by using the application server capabilities. In an embedded mode, jBPM provides an extension point for implementing an application-specific access security mechanism.

org.kie.api.task.UserGroupCallback
   boolean existsUser(String userId)
   boolean existsGroup(String groupId)
   List<String> getGroupsForUser(String userId,List<String> groupIds, List<String> allExistingGroupIds)

The userGroupCallback interface implementation can be attached to the process runtime by using the HumanTaskService factory

TaskService taskService = HumanTaskServiceFactory.newTaskServiceConfigurator().entityManagerFactory(emf).userGroupCallback(userGroupCallBack).getTaskService();

org.jbpm.services.task.identity.LDAPUserGroupCallbackImpl
org.jbpm.services.task.identity.JAASUserGroupCallbackImpl

AUDIT LOGGING
Audit logging is one of the widely used non-repudiation mechanisms, in which every action performed on the system is stored and is later used for resolving a dispute or analyzing the root cause of the dispute.

Another advantage is that we can use this data to analyze and find out the performance and quality indicators of the business processes.

The audit log is stored as three data models:
Process instance log: Stores the data corresponding to interactions with the process instance life cycle
Node instance log: Stores the data corresponding to the life cycle of a node in the process. A node refers usually to an activity in the business process
Variable instance log: Stores the data corresponding to the changes in process variables in a process instance.

Maintainability
The maintainability of a system can be considered to be a measure to determine how easily the repair actions can be performed.
•	The ease of fixing issues in a deployed system (if any)
•	Improvements in the system to match the changing business needs
•	Coping with infrastructure changes in the deployment environment

jBPM provides a full-fledged modeling, simulation, and deployment tooling environment

jBPM supports multiple deployment architectures

The architecture of the system is based on the following standards
•	Modeling based on BPMN
•	Simulation based on BPsim
•	Human tasks based on WS-HT
•	Persistence based on JPA
•	Transaction management based on JTA

Fault tolerance
Fault tolerance indicates the ability to operate in a predictive manner, when one or more failures happen in the system

jBPM uses the exception handling approach to be fault-tolerant.

Exception handling in process definitions
•	Error events can be used to specify the occurrence of an unexpected situation. Compared to Java programming, this is similar to throwing an error.
•	Compensation can be used to specify what to do when an error has occurred; this is similar to the catch operation construct in a Java program
The advantage of using exception handling at a process level is that the exception scenarios are visible in the process, thus making the monitoring and analysis of these scenarios easier, thereby contributing to continuous improvements of the process.

Exception handling for domain-specific processes
When we define new custom workitem handlers that form custom, business-specific activities in a process, we can specify mechanisms to handle exception scenarios

SignallingTaskHandlerDecorator
This decorator catches an exception during the life cycle methods of an activity and signals the process instance using a configurable event

LoggingTaskHandlerDcorator
This decorator catches the exceptions during the life cycle methods of the activity of the logging mechanism. This feature can be used in less critical areas where a process exception can just be a warning in the log.
 
Chapter 8. Integrating jBPM with Enterprise Architecture

Setting the context
 

Services provided by jBPM
JBPM provides an API to access its features – 1) in same JVM (embedded) 2) outside system boundary.

The following are the services provided by jBPM:
•	Definition service: This helps to define a process and analyze its content
•	Deployment service: This helps to deploy a business process and the associated artifacts
•	Process service: This helps to start a process instance from the process definitions, manage the life cycle of the instance, and interact with them using signals
•	User task service: This helps to manage the human task life cycle
•	Runtime data service: This helps to get the details of the data during jBPM runtime regarding process, process instance, tasks, and audit trails

Creating custom workitem handlers
Workitem handlers are used to specify domain-specific services to a BPMN activity

For creating a workitem handler, we have to implement the org.kie.runtime.instance.WorkItemHandler interface
•	WorkItemManager.completeWorkItem(long workItemId, Map<String, Object> results)
•	WorkItemManager.abortWorkItem(long workItemId)

Registering custom work item
ksession.getWorkItemManager().registerWorkItemHandler("Notification",
new NotificationWorkItemHandler());

Integrating with JEE
JBPM provides out-of-the-box support for JEE integrations. It provides EJB remote and local interfaces for accessing the above-listed services.

EJB remote interfaces
The EJB local interface
@EJB
ProcessService processservice;

ProcessService processservice = (Processservice)
  InitialContext.lookup("java:jbpm/Processservice");

Integrating in SOA and EDA environments
Integrating with REST services
org.jbpm.process.workitem.rest.RESTWorkItemHandler

THE REST SERVICE
THE CLIENT – REST HANDLER CONFIGURATION

The SOAP WebService
THE JAX-WS SERVICE
The client – process and service task handler configuration
Process definition
Service task handler

The WebServiceWorkItemHandler class

jBPM as a remote service
This remote service layer opens up a number of possibilities for providing the stakeholders with a flexible, open architecture, in order to satisfy and to quickly react to changing application requirements, for instance
•	A number of external application systems may require to occasionally connect to the jBPM runtime in order to check some task or retrieve some process information
•	The jBPM operations manager may be constrained to perform administration tasks by submitting a batch of commands via HTTP only

jBPM ships with the following remote service interfaces
•	REST API
•	JMS API
•	Java Remote API (wrapper on REST or JMS)
•	SOAP API
All of these services are exposed by the jBPM KIE workbench, and as such, they are available only when the jbpm-console web application is deployed in a container.

The REST API
•	Runtime: (/runtime/ path) provides the user with process instance creation, process instance querying, and workitem operations
•	History: (/history/ path) provides with auditing data
•	Task: (/task/ path) provides task operation and task query methods
•	Deployments: (/deployments/ and /deployment/ path) provides deployments management operations

AUTHENTICATION
REST service operations check for the basic authentication user ID of your current HTTP session

The remote Java API
The API depends on the jBoss RESTEasy REST implementation and the HornetQ JMS client library


Transactions
All the remote API methods throw a RemoteApiException exception to indicate that the remote call (either REST or JMS) has failed
The SOAP API execute operations throws CommandWebServiceException.

If you need a tight integration and transaction propagation mechanism, you should consider moving to an EJB layer wrapping the full-fledged jBPM services




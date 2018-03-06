NOTE
The source code for the remote services project is hosted at https://github.com/droolsjbpm/droolsjbpm-integration/tree/master/kie-remote.




Masterring jBPM6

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




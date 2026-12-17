# Ch1 summary: how the platform runs your work

## 1. Multitenancy and org types
  Multitenancy is an architecure where all the customer org coexist and share same resources, Salesforce imposes governor limits to make sure no org is overusing any resources like database, SOQL, CPU time, heap. 
= (Dev Edition, scratch org, 4 sandbox types: one line each, with storage / refresh)
= Dev Edition is a free developer edition that Salesforce provides for practicing and overview. It is free and anyone can signup. Where as Scratch org is short lived org created form the Git project using Salesforce CLI, it is empty when created, we need to push code to it. Both Dev and Scratch orgs are not created from production, this is the biggest difference between Sandboxes and these. 
= There are 4 types of sandboxes Develper, Develper pro, partial and full. The difference among these are in three categories Production data, Storage, Refresh. 
   Developer : It got no proudction data, 200 MB storage, can be refreshed daily
   Developer pro : It got no production data too, 1GB storage, can be refreshed daily. 
   Partial : It get productoin data, but choosen from templates, 5GB storage, can be refreshed for every 5 days. 
   Full : It get full production data, same as proudction, can be refreshed once in every 29 days. 

## 2. Who runs the code, and what's checked
=  Both User mode and system mode chek object and field level checks while running the apex code. If the code is running in system mode running user's object and field permission checks are skipped where are if it is user mode running user's object and field permissions are checked. 
- (sharing keywords: what they control)
= There are three types of sharing keywords with sharing, without shring, inherited sharing. These enforces record level security in the running class. 
  - With Sharing : If this keword is used record level security rules are respected and only those records that running user has access to are fallen into the code execution. 
  - Without Sharing : If this keyword is used, record level security rules are skipped and all the records are fallen to the queries even if the running user has no access to. 
= There is big different between apex class/trigger versions 66 & earlier and 67 and later. Classes/Triggers with 66 version by default run in system mode and sharing rules are not respected. Where as 67 and later classes/triggers by default run in user mode and all the sharing rules are respected. So updating the versions of apex class and trigger should be carefully done. To avoid the worry it is better to explicitely write sharing keyword and SOQL keywords like with user_mode, with system_mode etc.,.

## 3. Transactions and rollback 
= Transaction is a unit of work done togather, When there is exception which is not handled or uncaught excpetion entire transaction is rolled back that means all the records written, queues enqueued, apex email services, after commit platform events which are waiting are rolledback. These are done only when transaction is completed. And there are few thing which are not rolled back even the originating transaction is failed like publish immediately platform event, callout, variables. 

= Locking(For Update) - When we use a DML on a record, it is not saved immediately, Salefsorce writes it tempararily and locks it so that no other code/user can modify it till the transaction is completed this is default behaviour. Someties we need few records need to be locked without DML to prevent any other code/user updating it, in that case we use this keyword. 

## 4. Transaction limits (sync / async)
- (SOQL, rows, DML, DML rows, CPU, heap, callouts: with numbers)
TYPE  | SYNC | ASYNC
SOQL -  100 - 200
SOQL ROWS - 50K - 50K 
DML - 150 -150 
DML ROS - 10K - 10K 
CPU - 10 sec - 60 sec 
Heap - 10 MB - 25 MB 
Callots - 100 - 100
Total Callout time - 120 sec - 120 sec 

## 5. Org limits
- (storage, daily API calls, 24-hour async pool, elastic: with numbers)
= Storage - Data storage - 10 GB base + 20 MB per user, File storage 10 GB + 2BG per user. 
= Daily API calls - 100K + 1000 * user license
= 250K or 200 * user licese whichever is greater
= Elastic is beta feature when enabled Salesforce gives extra 250 async execution but runs with at slower speed. 
## 6. Sync vs async + where time goes
- (when to use each; the 4 async tools in one line each)
  - @future - Classic async tool, when the operating is simple and doesn't need sObject or list of sObject as param, it has no tracking feature. 
  - Queue - Modern, use it for most of async operatings, it returns Id where we can track, can be chained, can use Finalizer class which get's executed for both success and failure of the class, can pass both normal and sObject params. 
  - Batch - use it for bulk data processing, built in positining, chunk division. 
  - Schedule - user to schedule a piece of work at certain time, it has sync limits, use it for calling a batch or queue. 
- (CPU vs total time: how to find the slow layer)
 - CPU time is time taken by application layer(actual code like loops, ifs, building CSV or strings), total time is time taken by entire code execution which includes time taken by both applicaiton layer and database layer. If CPU time is close to total time that means applicatoin is layer is sow, if CPU time is no way close to total time that means database layer is taking more time. 

## 7. Design within constraints
- (Flow vs sync vs Batch vs Cursor + Queueable vs outside: when each fits)
- FLOW - When admins owns and need to change. 
- Sync - btw flow runs in sync, sync code can modify max 10k records at max, use it for simple and quick tasks where response needs to be shown right away. 
- Batch - Salesforce built in bulk processing tool, positining, chunk division is provides by Salesforce, but there is limit of 5 active batch jobs at a time. 
- Cursor vs Chained Queueable - new, it used queueable classes with Cursor class, curose fetches and hold bulk records and we can fetch any chunk for each job, and at the end of each job we chain the next job from where it finishes. It has it's own lmitatoins like if one job fails entier chain is stopped, possibilty of bugs due to manual handling of chunks. 


## 8. Mistakes I made (and the correct rule)
- integer division, middleware vs warehouse, callout vs inbound
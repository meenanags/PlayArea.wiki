# MQ - Message Queue


AS400 Message - MSGQ and Data Queue 

# MQSERIES Queue

MQSeries means commercial messaging and queuing. It allows business
applications to integrate and communicate across a spectrum of desktop
and mainframe systems, overcoming inconsistencies with different network
protocols and all major commercial platforms. Key benefits of this
award-winning market leader are:

MQI - Message Queuing Interface


The key advantages of MQSeries over AS/400 data queuing are:
• MQSeries message queues are secure. Persistent messages survive a
system restart.
• MQSeries enables application programs running on different platforms
to communicate with each other using the Message Queuing Interface
(MQI) which is consistent over all platforms.


Message Queue is used to send and receive data. It is like messenger.

AS400 Message queue is storage for all the messages that are sent to users, programs or a workstation device. 

## Important Points

* Request and Response
* Some times we can use only one Queue for both request and response
* Some time Separate queue for Request and Response
* We can set the response time, if we did not receive the response in 30 seconds we can send time out error. Then we need to manually clear the response when it got the response (delayed response)
* Once we read the message from request Queue - GET MQ Data, then message will be deleted from the request Queue
* To write the response - PUT MQ 
* Persistent messages are written out to logs and if we restart the queue manager still the message will be there
* 

### Messaging   
Programs communicate by sending each other data in messages rather than calling each other directly.

### Queuing  
Messages are placed on queues in storage, allowing programs to run independently of each other, at different speeds and times, in different locations, and without having a logical connection between them.


## What is a message queue?
A message queue, known simply as a queue, is a named destination to which messages can be sent. Messages accumulate on queues until they are retrieved by programs that service those queues.
Queues reside in, and are managed by, a queue manager, (see Message queuing terminology ). The physical nature of a queue depends on the operating system on which the queue manager is running. A queue can either be a volatile buffer area in the memory of a computer, or a data set on a permanent storage device (such as a disk). The physical management of queues is the responsibility of the queue manager and is not made apparent to the participating application programs.
Programs access queues only through the external services of the queue manager. They can open a queue, put messages on it, get messages from it, and close the queue. They can also set, and inquire about, the attributes of queues.

### Create Message Queue (CRTMSGQ)

[CRTMSGQ] (<https://www.ibm.com/support/knowledgecenter/en/ssw_i5_54/cl/crtmsgq.htm>)

### CHGMSGQ
### CLRMSGQ
### DSPMSGQ
### WRKMSGQ



## Types of MQ's

* Persistent Queue - Keep stacking up. When the program are active this will process all the messages. 

* Non Persistent Queue


## Amway Examples

AMS one queue for request and response

# DATA QUEUE

* In ISD we used data Queue instead of message queue
* latest data queues - Kafka etc
* 


 

*    It is used for making asynchronous communication between the two jobs. If we are sending data from one job to another using data queue using QSNDDTAQ API, but at that time the receiver job is not active, then the data will be there in the queue and whenever the receiver job becomes active, it retrieves the data using the QRCVDTAQ API.
*    It facilitates fastest communication compared to when we use other things to communicate like dataarea, message queue or database files.
*    It can yet be used for synchronous communication also or within the same job.
*    We use APIs to make communication e.g. QSNDDTAQ, QRCVDTAQ.
*    The content of the data queue is messages in free format.
*    The messages on the data queue is stored in 
  * FIFO, 
  * LIFO or 
  * KEYED -  means the messages can be retrieved using key value associated with the messages. In case of *KEYED we need to mention key length also.
*    First create the data queue by using CRTDAQ command
*    Data query is nothing but a queue in which are program can send a data and other program or the same program can receive the program. QSNDDTAQ is stored in QSYS.

*    We can create data queue on local system or on remote system by making the data queue type as *DDM. By default it will be *STD. In case of DDM data queue, we need to mention Remote data queue name(RMTDTAQ) and remote system name(RMTLOCNAME) also as parameter.

*    QSNDDTAQ

By using this command sent data same / another program.

QSNDDTAQ   PARM (QUEUE-NAME LIB  &LEN  &DAT)

·         QRCVDTAQ

By using this command receive data same /another program

QRCVDTAQ   PARM (QUEUE-NAME LIB &LEN &DAT &WAIT)

** AS400 Code

```
Columns . . . :    1 100                       Browse                      IROBO1/QRPGLESRC
 SEU==>                                                                          DTAQ01_RPG
 FMT D  .....DName+++++++++++ETDsFrom+++To/L+++IDc.Keywords++++++++++++Comments++++++++++++
        *************** Beginning of data ************************************************
0001.00      DQueue            S             10A   INZ('DTAQ000')
0002.00      DLib              S             10A   INZ('IROBO1')
0003.00      DLen              S              5  0 INZ(100)
0004.00      DData             DS
0005.00      DSYSNAME                         8
0006.00      DDOMAIN                          5
0007.00      DADDRESS                        30
0008.00      DWait             S              5  0 INZ(0)
0009.00
0010.00       *-------------------------------------------------------------
0011.00       * Main section of the program
0012.00       *-------------------------------------------------------------
0013.00      C                   EXSR      RCVDATA
0014.00      C     DATA          DSPLY
0015.00      C                   SETON                                        LR
0016.00       *
0017.00       *
0018.00       *---------------------------------------------------------------------
0019.00       *  Call the API to recive the DATA form the DATAQ
0020.00       *---------------------------------------------------------------------
0021.00      C     RCVDATA       Begsr
0022.00       *
0023.00      C                   Call      'QRCVDTAQ'
0024.00      C                   Parm                    Queue
0025.00      C                   Parm                    Lib
0026.00      C                   Parm                    Len
0027.00      C                   Parm                    Data
0028.00      C                   Parm                    Wait
0029.00       *
0030.00      C                   EndSr
0031.00
        ****************** End of data ****************************************************
```



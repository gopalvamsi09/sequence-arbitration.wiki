Welcome to the sequence-arbitration wiki!
# UVM SEQUENCE ARBITRATION
When multiple sequences trying to access a same driver at the same time, the sequencer schedules the sequences through a process called arbitration. The sequencer gives access to certain sequence over others based on the modes called arbitration modes.

![image](https://user-images.githubusercontent.com/113415528/198255475-39f72eac-229c-49bb-8c27-6c663719acf7.png)

                                 Fig 1 : Arbitration in Sequencer

In the above figure, these 4 concurrent sequences races to gain the grant so that their Transaction items could be sent to the DUT via Driver.



There are 6 different arbitration modes. They are:


|      Arbitration Name   |        Algorithm              |
|       :---:             |       :---:                   |
| SEQ_ARB_FIFO            | This is the default sequencer arbitration algorithm. It grants requests in FIFO order. Priorities will not considered.|
| SEQ_ARB_RANDOM          | It grants requests in random. Priorities will not considered.|
| SEQ_ARB_WEIGHTED        | It grants requests based on the priority values.|
| SEQ_ARB_STRICT_FIFO     | Sequences with high priority value will be granted in FIFO order.|
| SEQ-ARB_STRICT_RANDOM   | Sequences with high priority value will be granted randomly.|
| SEQ_ARB_USER            | Grants are done based on the user defined algorithm.|

**Note:** Different simulators and versions have different arbitration names like as **UVM_SEQ_ARB_FIFO** or **SEQ_ARB_FIFO**.

**set_arbitration method :** 

To set a particular arbitration mechanism, the set_arbitration function is used and it is defined in the uvm_sequencer_base class.  

**syntax:**  

`<sequencer_name>.set_arbitration(<Arbitration_name>);`  

**get_arbitration method :**  

The get_arbitration function returns the current arbitration mode or algorithm set for the sequencer.  

**syntax:**  
  
`<sequencer_name>.get_arbitration();` 

**setting priority value :**  

We are executing sequences using start() method. The start method has the this_priority parameter, by default this_priority parameter has the default value is 100. So this value can be changed when the start() method was called.

**syntax:**  

`<sequence_name>.start(<sequencer>,.this_priority=<priority value>)`


## SEQ_ARB_FIFO : 

 

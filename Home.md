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

This is the default arbitration method where the sequences are started in parallel and execute them in the FIFO order without the consider of the priority values.
  
Let understand this by an examples with priority and without priority values.

**without priority :**  

```
   class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_FIFO);
    fork

      s[0].start(e.a.seq);
      s[1].start(e.a.seq);
      s[2].start(e.a.seq);
      s[3].start(e.a.seq);

    join
    ...
    ...
    endclass
```  

Here in this example the 4 sequences are created and starts in parallel and not giving any priority, so by default it has the priority value has 100.

**output :**  


![image](https://user-images.githubusercontent.com/113415528/198506674-a352e321-dacd-4a40-a708-227c8012b84e.png)


Here all the 4 sequences are started in parallel inside a fork join block and the sequences has ended in the order that the sequence s[0] has ended first as it is comes in first then s[1], s[2] and last s[3] because it undergoes in the FIFO order.  

**with priority :**  

```
   class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_FIFO);
    fork

      s[0].start(e.a.seq,.this_priority(200));
      s[1].start(e.a.seq,.this_priority(400));
      s[2].start(e.a.seq,.this_priority(300));
      s[3].start(e.a.seq,.this_priority(100));


    join
    ...
    ...
    endclass
```  

In this example the priorities are given. The sequence s[1] has the highest priority then s[2], s[0] and s[3].

**output :**  

![image](https://user-images.githubusercontent.com/113415528/198509021-12c7cb3e-cb16-4ad1-9f01-66d87b159c68.png)

The output shows that the sequences are executed in the first in first out order but not based upon the priority values.  

## SEQ_ARB_RANDOM :  

The sequences are executed in random manner but not consider the priority values.  

**without priority :**  

```
   class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_RANDOM);
    fork

      s[0].start(e.a.seq);
      s[1].start(e.a.seq);
      s[2].start(e.a.seq);
      s[3].start(e.a.seq);

    join
    ...
    ...
    endclass
 ```  

**output :**

![image](https://user-images.githubusercontent.com/113415528/198511118-63e8c54d-6e35-4ed6-83ae-4673451103df.png)

Here the sequences are executed randomly based upon the simulator generated random sequences.  

**with priority :**  

```
   class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_RANDOM);
    fork

      s[0].start(e.a.seq,.this_priority(200));
      s[1].start(e.a.seq,.this_priority(100));
      s[2].start(e.a.seq,.this_priority(500));
      s[3].start(e.a.seq,.this_priority(100));

    join
    ...
    ...
    endclass
```  

In this example the priorities to the sequences are given.  

**output :**  

![image](https://user-images.githubusercontent.com/113415528/198511937-26141d15-5d04-4a38-9bdd-dd1e0ae59fbb.png)  

Here the the sequences executed randomly but not depend on the priority values so sequence s[3] has ended first even though it has least priority value, then s[2], s[1] and s[0].  

## SEQ_ARB_WEIGHTED :  

In this arbitration mode the sequences are executed based on the weight of the sequence. Here the priority values are considered as the weighted value. So the more priority value the more chance to execute that sequence. If two or more sequences has the same weighted value or priority value, the simulator executes sequences in random manner.  

**without priority :**  

```
   class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_WEIGHTED);
    fork

      s[0].start(e.a.seq);
      s[1].start(e.a.seq);
      s[2].start(e.a.seq);
      s[3].start(e.a.seq);

    join
    ...
    ...
    endclass
```  

**output :**  





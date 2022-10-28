Welcome to the sequence-arbitration wiki!
# UVM SEQUENCE ARBITRATION
When multiple sequences trying to access a same driver at the same time, the sequencer schedules the sequences through a process called arbitration. The sequencer gives access to certain sequence over others based on the modes called arbitration modes.

![image](https://user-images.githubusercontent.com/113415528/198255475-39f72eac-229c-49bb-8c27-6c663719acf7.png)

                                 Fig 1 : Arbitration in Sequencer

In the above figure, these 4 concurrent sequences races to gain the grant so that their Transaction items could be sent to the DUT via Driver.



There are 6 different arbitration modes. They are:


|      Arbitration Name   |        Algorithm              |
|       :---:             |       :---:                   |
| [SEQ_ARB_FIFO](https://github.com/gopalvamsi09/sequence-arbitration/wiki#seq_arb_fifo)            | This is the default sequencer arbitration algorithm. It grants requests in FIFO order. Priorities will not considered.|
| [SEQ_ARB_RANDOM](https://github.com/gopalvamsi09/sequence-arbitration/wiki#seq_arb_random)          | It grants requests in random. Priorities will not considered.|
| [SEQ_ARB_WEIGHTED](https://github.com/gopalvamsi09/sequence-arbitration/wiki#seq_arb_weighted)        | It grants requests based on the priority values.|
| [SEQ_ARB_STRICT_FIFO](https://github.com/gopalvamsi09/sequence-arbitration/wiki#seq_arb_strict_fifo)     | Sequences with high priority value will be granted in FIFO order.|
| [SEQ_ARB_STRICT_RANDOM](https://github.com/gopalvamsi09/sequence-arbitration/wiki#seq_arb_strict_random)   | Sequences with high priority value will be granted randomly.|
| [SEQ_ARB_USER](https://github.com/gopalvamsi09/sequence-arbitration/wiki#seq_arb_user)            | Grants are done based on the user defined algorithm.|  

**Note:** Different simulators and versions have different arbitration names like as **UVM_SEQ_ARB_FIFO** or **SEQ_ARB_FIFO**.

**set_arbitration method** 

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


## SEQ_ARB_FIFO  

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

                      Fig 2 : output of SEQ_ARB_FIFO without priority.


Here all the 4 sequences are started in parallel inside a fork join block and the sequences has ended in the order that the sequence s[0] has ended first as it is comes in first then s[1], s[2] and last s[3] because it undergoes in the FIFO order.  

**Git Lab code link :**  

**Git Lab output link :**    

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

                             Fig 3 : output of SEQ_ARB_FIFO with priority.

The output shows that the sequences are executed in the first in first out order but not based upon the priority values.  

**Git Lab code link :**  

**Git Lab output link :**    

## SEQ_ARB_RANDOM   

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

                                 Fig 3 : output of SEQ_ARB_RANDOM without priority.

Here the sequences are executed randomly based upon the simulator generated random sequences.  

**Git Lab code link :**  

**Git Lab output link :**  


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

                                 Fig 4 : output of SEQ_ARB_RANDOM with priority.

Here the the sequences executed randomly but not depend on the priority values so sequence s[3] has ended first even though it has least priority value, then s[2], s[1] and s[0].  

**Git Lab code link :**  

**Git Lab output link :**  

## SEQ_ARB_WEIGHTED   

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

![image](https://user-images.githubusercontent.com/113415528/198516780-2da061dc-9a14-46fb-825b-26299b518934.png)  

                                             Fig 5 : output of SEQ_ARB_WEIGHTED without priority.

The output above sequencer executes the sequences in the random manner because all the sequences has the same default priority value or weighted value.  

**Git Lab code link :**  

**Git Lab output link :**  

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

      s[0].start(e.a.seq,.this_priority(300));
      s[1].start(e.a.seq,.this_priority(100));
      s[2].start(e.a.seq,.this_priority(400));
      s[3].start(e.a.seq,.this_priority(100));

    join
    ...
    ...
    endclass
```  

Here the priority values acts like as the weighted value.  

**output :**  

![image](https://user-images.githubusercontent.com/113415528/198517782-4d39468a-67cb-4a24-8f5c-2c337e639c3d.png)  

                                   Fig 6 : output of SEQ_ARB_WEIGHTED with priority.

As you can see in the output the sequence s[2] is executed and ended first because it has the high weighted value, then s[2], s[1] and last s[0].  

**Git Lab code link :**  

**Git Lab output link :**  

## SEQ_ARB_STRICT_FIFO   

In this strict FIFO arbitration mode the sequencer executes the sequences based on the priority value. The high priority value sequence has first occurred. If two or more sequences has the same priority value then sequencer executes them in the FIFO order.  

**without priority :**  
```
    class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_STRICT_FIFO);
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

Here priority values are not given so all the sequences has the same priority values so all the sequences are executed by the sequencer in FIFO order like as the arbitration mode "SEQ_ARB_FIFO".  

**output :**  

![image](https://user-images.githubusercontent.com/113415528/198520351-28d90b52-a2e6-487a-8129-4ee103c5ccd7.png)  

                                   Fig 7 : output of SEQ_ARB_STRICT_FIFO without priority.

In this output the sequences are executed in the FIFO order. The first one first executed then next and soon.  

**Git Lab code link :**  

**Git Lab output link :**  

**with priority :**  

```
    class test extends uvm_test;
    ...
    ...
   sequence1 s[4];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_STRICT_FIFO);
    fork

      s[0].start(e.a.seq,.this_priority(300));
      s[1].start(e.a.seq,.this_priority(100));
      s[2].start(e.a.seq,.this_priority(400));
      s[3].start(e.a.seq,.this_priority(100));

    join
    ...
    ...
    endclass  
```  

**output :**  

![image](https://user-images.githubusercontent.com/113415528/198521110-660bd7ce-3b3f-4952-9f8e-435dc6e014a5.png)  

                               Fig 8 : output of SEQ_ARB_STRICT_FIFO with priority.

Here in this output sequence s[2] was executed first because it has high priority value(400), next s[0] whose priority value value is 300 then s[1] and s[3], both has same priority value so they executed in FIFO order so s[1] is executed first than s[3] because it comes first.  

**Git Lab code link :**  

**Git Lab output link :**  

## SEQ_ARB_STRICT_RANDOM   

The SEQ_ARB_STRICT_RANDOM arbitration mode, the sequencer executes the sequences based on the priority value. If two or more sequences has the same priority value then sequencer schedules them in the random order.  

**without priority :**  

``` 
    class test extends uvm_test;
    ...
    ...
   sequence1 s[5];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_STRICT_RANDOM);
    fork

      s[0].start(e.a.seq);
      s[1].start(e.a.seq);
      s[2].start(e.a.seq);
      s[3].start(e.a.seq);
      s[4].start(e.a.seq);

    join
    ...
    ...
    endclass 
```  

Here in this code the priority values will not given so the sequencer schedules the sequences in random manner like as the SEQ_ARB_RANDOM mode. 

![image](https://user-images.githubusercontent.com/113415528/198523263-a0b57693-b45d-4acb-90f3-938c24dcfb22.png)  

                                                 Fig 9 : output of SEQ_ARB_STRICT_RANDOM without priority.

The output shows that the sequences are executed and completed in random manner based upon the simulator.  

**Git Lab code link :**  

**Git Lab output link :**  

**with priority :**  

``` 
    class test extends uvm_test;
    ...
    ...
    sequence1 s[5];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_STRICT_RANDOM);
    fork

      s[0].start(e.a.seq,.this_priority(300));
      s[1].start(e.a.seq,.this_priority(200));
      s[2].start(e.a.seq,.this_priority(200));
      s[3].start(e.a.seq,.this_priority(200));
      s[4].start(e.a.seq,.this_priority(200));
      s[5].start(e.a.seq,.this_priority(500));

    join
    ...
    ...
    endclass
```  

**output :**

![image](https://user-images.githubusercontent.com/113415528/198527216-84d1262b-022b-4a81-aabd-2d680cbc8ea9.png)  

                                              Fig 10 : output of SEQ_ARB_STRICT_RANDOM with priority.


Here the sequences are executed based upon the priority value. s[5] has high priority value so it executes first then s[0] has priority value 300 so it executes next. Remaining sequences has same priority values so they are executed in randomly.  

**Git Lab code link :**  

**Git Lab output link :**  

## SEQ_ARB_USER  

If none of the above modes does not satisfy your needs you can create your own arbitration scheme by extracting the uvm_sequencer class and defines it user_priority_arbitration function.  

**syntax :**  
`virtual function integer user_priority_arbitration(integer avail_sequences[$])`  

This method inputs a Sequences queue as an argument. The user implemented algorithm needs to return an integer to select one of the Sequence from the Sequence queue.  

By default the function has the following code:

```
virtual function integer user_priority_arbitration(integer avail_sequences[$]);
    return avail_sequences[0];
endfunction
```  

**snippet :**  

```
class sequencer extends uvm_sequencer#(transaction);
 ...
 ...
 virtual function integer user_priority_arbitration(integer avail_sequences[$]);
    int end_index;
    end_index=avail_sequences.size()-1;
    return(avail_sequences[end_index]);
  endfunction

endclass

 class test extends uvm_test;
    ...
    ...
   sequence1 s[5];
    ...
    ...
    e.a.seq.set_arbitration(SEQ_ARB_USER);
    fork

      s[0].start(e.a.seq);
      s[1].start(e.a.seq);
      s[2].start(e.a.seq);
      s[3].start(e.a.seq);
      s[4].start(e.a.seq);

    join
    ...
    ...
 endclass
```  

In the above example of user defined user_priority_arbitration() method, Sequence priority order is reversed by overriding the function.

**output :**

![image](https://user-images.githubusercontent.com/113415528/198557458-31e48395-4f77-42a7-9c9c-279fc8e302fa.png)  

                                              Fig 11 : output of SEQ_ARB_USER .

The output shows that the sequences are scheduled and executed by the sequencer in the reverse order from s[4] to s[0].  

**Git Lab code link :**  

**Git Lab output link :**  







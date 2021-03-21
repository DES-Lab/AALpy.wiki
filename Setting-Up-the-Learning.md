To learn any system, simply implement the reset (pre and post) and step methods of the SUL interface.
For automata supported by AALpy, SUL implementations already exist. For more detailed explanation and examples on how to implement SUL interface take a look at the **SUL Interface, or How to Learn Your Systems** section of the Wiki.

Once you have implemented SUL, you need to select the equivalence oracle. For more detailed discussion about conformance checking and equivalence oracles, please refer to the **Equivalence Oracles and Conformance Checking** section of the Wiki.

Once you have done so, you should have an input alphabet, implemented SUL and an equivalence oracle. Now let us **some, but most used and valuable** parameters that you can customize while learning. For in depth look for all parameters, take a look at the official documentation.

## Common Learning Options

### Printing Learning Progress

```
----------------------------------------
Prefixes / E set |()    |('b',) |('a',) 
----------------------------------------
()               |True  |False  |False  
----------------------------------------
('a',)           |False |False  |True   
----------------------------------------
('b',)           |False |True   |False  
----------------------------------------
('b', 'a')       |False |False  |False  
========================================
----------------------------------------
('a',)           |False |False  |True   
----------------------------------------
('b',)           |False |True   |False  
----------------------------------------
('a', 'a')       |True  |False  |False  
----------------------------------------
('a', 'b')       |False |False  |False  
----------------------------------------
('b', 'a')       |False |False  |False  
----------------------------------------
('b', 'b')       |True  |False  |False  
----------------------------------------
('b', 'a', 'a')  |False |True   |False  
----------------------------------------
('b', 'a', 'b')  |False |False  |True   
----------------------------------------
```

### Returning Learning Statistics

## Learning Deterministic Systems

### Cache

### Counterexample Processioning

### Suffix Options
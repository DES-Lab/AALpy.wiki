
### SUL Interface

The system under learning (SUL) is a basic abstract class that all systems that you want to learn have to implement.
When inferring loaded or randomly generated automata, one only has to pass it to the appropriate SUL found in 
[aalpy/SULs/AutomataSUL.py](https://github.com/EdiMuskardin/AALpy/blob/master/aalpy/SULs/AutomataSUL.py).
However, if you want to learn any other system, you have to implement a system reset and step method.

Reset is divided in
- pre() : initialization/startup of the system
- post() : gracefull shutdown of the system/memory cleanup

The step method received an element of the input alphabet.
Based on the received element certain action is performed.
Membership query is a sequence of steps.

For further examples on how to implement SUL refer to:
[aalpy/SULs/](https://github.com/EdiMuskardin/AALpy/blob/master/aalpy/SULs/)

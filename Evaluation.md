All experiments were conducted on the Dell L attitude 5410. **PyPy 3.9** was used insted of **CPython**. With **CPython**, all experiments will take several times longer.

Runtime of the deterministic L* with respect to the size of the automaton (left) and alphabet size (right). In the first scenario alphabet size was set to 10, while in the second scenario number of states was set to 1000. 
![Deterministic Evaluation](https://github.com/EdiMuskardin/AALpy/blob/master/Benchmarking/deterministic_evaluation.PNG)

When inferring real-world systems, minimal overhead/computation introduced by AALpy pales in comparison to the interaction with the system. Therefore using caching is very much advised.
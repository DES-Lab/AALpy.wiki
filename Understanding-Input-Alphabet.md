### Input alphabet
Input alphabet is a list of any hashable object, most often strings or integers.
In the step method of the SUL interface receives an element from input alphabet and
performs a system action based on it.

From standard automatons (loaded from file/randomly generated), input alphabet can be obtained with:
```python
automaton.get_input_alphabet()
```

To see how class methods and their arguments can be used as the elements of the input alphabet, check out
[aalpy/SULs/PyMethodSUL](https://github.com/EdiMuskardin/AALpy/blob/master/aalpy/SULs/PyMethodSUL.py)
 and learnPythonClass in [Examples.py](https://github.com/EdiMuskardin/AALpy/blob/master/Examples.py).

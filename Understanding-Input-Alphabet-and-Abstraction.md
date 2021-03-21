# Input alphabet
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

# Learning a Python Class

Suppose you have a Python class with the following signature and you want to learn it's behavior.
Each method returns a string output representing the response obtained from the MQTT broker.

```python
class MockMqttExample:

    def __init__(self):
        self.state = 'CONCLOSED'
        self.topics = set()

    def subscribe(self, topic: str):
        ...

    def unsubscribe(self, topic):
        ...

    def connect(self):
        ...

    def disconnect(self):
        ...

    def publish(self, topic):
        ...
```

We can approach setting up the SUL in two ways.

## Standard way


## Learning Python Class
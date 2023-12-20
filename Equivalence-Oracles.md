Equivalence queries are answered by conformance testing. Given a current hypothesis, an equivalence oracle will either (try to) find a counterexample between the hypothesis and SUL or confirm the equivalence between the SUL and the current hypothesis.

Equivalence oracles can be found at: https://github.com/DES-Lab/AALpy/tree/master/aalpy/oracles

All oracles are supported when learning deterministic systems, while non-deterministic, stochastic, and context-free learning supports only RandomWalk and RandomWord equivalence oracles. Context-free learning also supports StatePrefixEqOracle.


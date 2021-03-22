Equivalence queries are answered by conformance testing. Given a current hypothesis, an equivalence oracle will either (try to) find a counterexample or confirm the equivalence between the system under learning and our hypothesis.

Equivalence oracles are found in AALpy are:
- [W-Method](https://emuskardin.github.io/AALpy/aalpy/oracles/WMethodEqOracle.html#WMethodEqOracle)
- [Random W-Method](https://emuskardin.github.io/AALpy/aalpy/oracles/WMethodEqOracle.html#RandomWMethodEqOracle)
- [Random Walk](https://emuskardin.github.io/AALpy/aalpy/oracles/RandomWalkEqOracle.html#RandomWalkEqOracle)
- [Random Word](https://emuskardin.github.io/AALpy/aalpy/oracles/RandomWordEqOracle.html)
- [Fixed Prefix + Random Walk](https://emuskardin.github.io/AALpy/aalpy/oracles/StatePrefixEqOracle.html)
- [k-State Transition Coverage](https://emuskardin.github.io/AALpy/aalpy/oracles/kWayStateCoverageEqOracle.html)
- [Transition/Same State Focus](https://emuskardin.github.io/AALpy/aalpy/oracles/TransitionFocusOracle.html)
- [Complete Breadth-First Exploration](https://emuskardin.github.io/AALpy/aalpy/oracles/BreadthFirstExplorationEqOracle.html#BreadthFirstExplorationEqOracle)
- [Cache-based](https://emuskardin.github.io/AALpy/aalpy/oracles/CacheBasedEqOracle.html)
- [Interactive Oracle](https://emuskardin.github.io/AALpy/aalpy/oracles/UserInputEqOracle.html)
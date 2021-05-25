Equivalence queries are answered by conformance testing. Given a current hypothesis, an equivalence oracle will either (try to) find a counterexample or confirm the equivalence between the system under learning and our hypothesis.

Equivalence oracles are found in AALpy are:
- [W-Method](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/WMethodEqOracle.html#WMethodEqOracle)
- [Random W-Method](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/WMethodEqOracle.html#RandomWMethodEqOracle)
- [Random Walk](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/RandomWalkEqOracle.html#RandomWalkEqOracle)
- [Random Word](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/RandomWordEqOracle.html)
- [Fixed Prefix + Random Walk](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/StatePrefixEqOracle.html)
- [k-State Transition Coverage](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/kWayStateCoverageEqOracle.html)
- [k-way Transition Coverage](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/kWayTransitionCoverageEqOracle.html)
- [Transition/Same State Focus](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/TransitionFocusOracle.html)
- [Complete Breadth-First Exploration](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/BreadthFirstExplorationEqOracle.html#BreadthFirstExplorationEqOracle)
- [Cache-based](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/CacheBasedEqOracle.html)
- [Interactive Oracle](https://des-lab.github.io/AALpy/documentation/aalpy/oracles/UserInputEqOracle.html)

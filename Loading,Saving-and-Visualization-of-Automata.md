AALpy can load, save, and visualize any supported automata.

### Loading and saving automatas to file
```python
from aalpy.utils import save_automaton_to_file, load_automaton_from_file, visualize_automaton

# loading automaton from file
dfa = load_automaton_from_file(path='path_to_the_file', automaton_type='dfa')
# if compute prefixes is set to true, prefix/shortest path till each state will be computed
mealy = load_automaton_from_file(path='path_to_mealy', automaton_type='mealy', compute_prefixes=True)
mdp = load_automaton_from_file(path='path_to_the_file', automaton_type='mdp')

# write dot representation of the automaton to file
save_automaton_to_file(mdp, path='new_mdp.dot')

# visualize automaton
# supported formats are 'png', 'svg', 'pdf'
visualize_automaton(dfa, file_type='pdf')

# print dot representation of the automaton to standard output
print(dfa)
```
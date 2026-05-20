# NFA to DFA Conversion & Pattern Matching

A collection of two Python notebooks implementing core concepts in automata theory: NFA to DFA conversion using the subset construction technique, and DFA/NFA-based pattern counting. All notebooks run on Google Colab.

---

## Background

A **Deterministic Finite Automaton (DFA)** is a theoretical model of computation where, for each state and input symbol, there is exactly one transition to a next state. DFAs are used to recognise patterns in strings efficiently.

A **Non-deterministic Finite Automaton (NFA)** is a generalisation of the DFA where a state can have zero, one, or multiple transitions for the same input symbol. While NFAs are often easier to design, every NFA can be converted into an equivalent DFA using the **subset construction** technique.

---

## Notebooks

### Task 1 – DFA and NFA Pattern Matching (`Task1.ipynb`)

**Problem:** Design a DFA and NFA that recognises the pattern `10101` in a string of 0s and 1s, taking overlapping occurrences into account.

**Contents:**
- NFA graph and transition function
- DFA graph and transition function (derived from the NFA using deduction)
- `DFA_count(input)` — counts overlapping occurrences of `10101` using the DFA
- `NFA_count(input)` — counts overlapping occurrences of `10101` using the NFA
- Test cases

**Approach:** Starting from the DFA (a special case of NFA), the NFA is derived by reversing the conversion, since converting an NFA produces a unique DFA.

---

### Task 2 – NFA to DFA Conversion (`task2.ipynb`)

**Problem:** Implement the subset construction technique to generate a DFA from a given NFA. The NFA recognises all binary strings where the **4th symbol from the end is `1`**.

**Contents:**
- NFA definition (states `q0`–`q4`, alphabet `{0, 1}`)
- `NFA_to_DFA(NFA, start_state, final_states)` — converts the NFA to a DFA using subset construction
- `rename_states(dfa, initial_state, final_states)` — renames frozenset-based DFA states to readable labels (`S0`, `S1`, ...)
- `draw_dfa(DFA, start_state, final_states)` — draws the DFA graph using `graphviz`, marking the start and final states
- A string input that passes through all states of the DFA

---

## Requirements

```
graphviz
```

Both notebooks are designed to run on **Google Colab** with no additional setup beyond installing `graphviz`.

## Usage

1. Open either notebook in Google Colab
2. Run cells sequentially
3. For Task 2, the DFA diagram will be rendered inline using `graphviz`

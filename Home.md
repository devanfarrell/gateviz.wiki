Welcome to the gateviz wiki!

Short term TODO:

1. Restructure the change inputs action

- [x] The input values should be held in the redux store outside of the raw circuit data. This is necessary to allow the visualization of the circuit to remain the same in the event of a reload (e.g. when an internal circuit is clicked)

- [x] *Hardcoded* The inputs also need to be self-aware of the number of inputs available
 The current inputs should be displayed
- [ ] When there is a difference between the current input and what is in the input box the button should change color

2. Implement the evaluate action
The evaluate action is going to take the values from the inputs reducer and put them in the circuit inputs and then evaluate the circuit. Should be held in the circuit reducer.

- [x] plumbing complete
- [x] circuit should rerender automatically.

3. Hierarchical circuit display
The render engine should take the breadcrumbs from the store and then select which portion of the circuit to display.
- [x] Breadcrumbs should expand and shink on component and breadcrumb click respectively
- [x] Circuit should display appropriate level based on breadcrumbs

4. Display wiring
The display should show colored connections between connectors, gates, and internal circuits.
- [ ] displays wiring
- [ ] displays colored wiring based on outputs result
- [ ] wiring path breakpoint definable in database and peeled off in build engine

5. Server-side circuit building
Circuit files should only contain top-level logic in the filing and future database

Mid-term TODO:
1. Add a database and database interaction. Almost guaranteed to be noSQL maybe MangoDB. Yet to be determined. For now, files will be hardcoded.

2. Implement flags
Current list
    1. Timing dependancy: added when a circuit has a dependency on the previous output of another piece of logic, (e.g. latches). The goal is to display a bubble inside the gate that explains why the input may not be as expected. If the dependency is outputting false as the end of the evaluation but was true before that will illustrate why an or gate, for example, will be true even if all dependencies are currently outputting false at the end of the evaluation.

3. A documentation tab that gives an explanation of a circuit and ideally even a truth table

Long-term TODO:
Make a circuit editing tool that allows users to create new circuits with a nice interface. You should be able to search other circuits and drag them onto your editing window.



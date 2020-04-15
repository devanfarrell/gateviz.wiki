Welcome to the gateviz wiki!

1. Refactor inputs
- [x] Create a side panel for interacting with the inputs rather than having them in a footer
- [x] Switch to toggles for single input circuits
- [ ] Clicking on the input on the top level should toggle the input
- [x] Feature auto-evaluate functionality with a checkbox
- [ ] Circuits with latches should not have the option to auto evaluate
- [x] Input busses should be a textbox input

2. Rework breadcrumbs
- [x] move them out of the footer (to the navbar?) A footer just for breadcrumbs is a little much.

3. Labels
- [x] Add labels to the circuit canvas

4. Do database things
- [ ] A individual flat circuit table
- [ ] A cached circuit table for large and frequently requested circuits

5. Implement flags
Current list
    1. Timing dependancy: added when a circuit has a dependency on the previous output of another piece of logic, (e.g. latches). The goal is to display a bubble inside the gate that explains why the input may not be as expected. If the dependency is outputting false as the end of the evaluation but was true before that will illustrate why an or gate, for example, will be true even if all dependencies are currently outputting false at the end of the evaluation.

6. Circuit Docs
A documentation tab that gives an explanation of a circuit and ideally even a truth table

7. Circuit edits
Make a circuit editing tool that allows users to create new circuits with a nice interface. You should be able to search other circuits and drag them onto your editing window.
 7.1 Make a game for the tutorial?

8. Database notes
A new node is created every edit to a circuit. Dependancies have to be updated manually like node modules. All changes are assumed to be breaking changes unless I'm able to build in some way to test for input output changes.

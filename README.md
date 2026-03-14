Boggle Solver 
============================

Overview
--------
This project is a Java implementation of a Boggle solver and supporting classes. 

Repository structure
--------------------
  - `Board.java` — represents the Boggle board state.
  - `Boggle.java` — main program / entry point for running the solver.
  - `Position.java` — coordinates and helper logic for board positions.
  - `Solver.java` — core algorithm that finds valid words on the board.
  - `Solution.java` — represents found words and results.
  - `TestBoggle.java` — simple test driver for verifying behavior.
  - `words.txt` — dictionary / word list used by the solver.
  - `boggle.uml` — UML design diagram (for reference).
  - `build.xml` — Ant build file (if you prefer Ant for building).


Notes
-----
- The solver expects the word list `words.txt` by default.
- The code and design are intended as an instructional project for implementing search and backtracking on a grid.
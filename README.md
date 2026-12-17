# modern_robotics

Implementation of key robotics algorithms based on screw theory introduced in the Modern Robotics textbook.
Covers matrix exponentials, matrix logarithms, screw theory, forward kinematics, Jacobian, inverse kinematics
(based on Newton-Raphson algorithm), time-scaling algorithms.

## File explanations
- `my_screw.ipynb` — NumPy version of robotics algorithms
- `my_screw2.ipynb` — SymPy version
- `robotics_chapter3.ipynb` / `robotics_chapter3(np).ipynb` — Chapter 3 exercises (screw theory verification)
- `robotics_chapter4_5.ipynb` / `robotics_chapter4_5(np).ipynb` — Chapter 4 and 5 exercises (forward kinematics verification)
- `robotics_chapter6.ipynb` — Chapter 6 exercises (inverse kinematics verification)
- `robotics_chapter9.ipynb` — Chapter 9 exercises (time scaling verification)
  
## Environment
```bash
pip install -r requirements.txt

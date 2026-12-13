# Robot motion and contact force

Two short Python notebooks from a linear algebra study group. Both start with a control decision that sounds reasonable, then change one assumption and measure what happens. Each notebook includes its plots, numerical checks and a small experiment to try.

## [01  ·  Can a glue nozzle keep moving level?](01-jacobian.ipynb)

A two-joint arm needs to move a nozzle left at **40 mm/s**. The joint speeds that work at pose A would send the nozzle **7.99 mm/s downward** at pose B. Recomputing the speeds with the new Jacobian brings vertical velocity back to zero within numerical precision.

The notebook checks the Jacobian against finite differences of the tip position. It compares three instantaneous velocities at fixed poses.

## [02  ·  Which force should a sanding robot control?](02-contact-force.ipynb)

A pad should press against a surface with **10 N** of force. A sideways load changes what a force sensor measures. Holding the pad model and controller gain fixed, the notebook compares two ways to interpret the same kind of measurement.

| Feedback signal | Normal force after 12 s | Predicted steady state |
| --- | ---: | ---: |
| Projection onto the surface normal | 9.996 N | 10.000 N |
| Magnitude of the force vector | 4.558 N | 4.359 N |

Removing the sideways load makes the two curves coincide. The notebook checks this prediction and tests what happens when the load reverses.

## Run the examples

Open either notebook on GitHub to read the saved results. To rerun the examples locally, install the packages in a Python environment and open JupyterLab.

```sh
python -m pip install numpy matplotlib jupyterlab
python -m jupyter lab
```

Select **Restart Kernel and Run All Cells**. Each notebook runs independently and uses no external data.

## Scope

These are English adaptations of study exercises. The plots come from numerical models. No physical robot or sensor measurements were used. The notebooks include additional verification checks for this edition.


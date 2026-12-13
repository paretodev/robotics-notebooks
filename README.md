# Robot motion and contact force

**Seokhee Han** · [Arm kinematics](01-jacobian.ipynb) · [Force feedback](02-contact-force.ipynb)

I created these exercises for a linear algebra study group I organize. I wanted us to predict what a robot would do before running the code. Would the nozzle stay level? Would a pad press harder or pull away? Both experiments use numerical models in Python.

![A 100 ms command interval reduces the final nozzle drop from 8.09 to 0.81 mm compared with 1 s. Projecting force onto the normal produces 9.996 N compared with 4.558 N using magnitude.](results.png)

## [01 · Why does the nozzle drift?](01-jacobian.ipynb)

A two-joint arm starts a horizontal seam at 40 mm/s. Halfway along it, reusing the initial joint speeds would move the tip **7.99 mm/s downward**. Recomputing the speeds from the current Jacobian cancels that instantaneous vertical motion.

How much does the tip drop between updates? Over a 10 s stroke, reducing the interval from 1 s to 100 ms cuts the final drop from **8.09 mm to 0.81 mm**. I checked the Jacobian with finite differences and the fixed command against a circular arc.

## [02 · How can a 10 N reading hide a 4.56 N contact force?](02-contact-force.ipynb)

With a 9 N sideways load, a controller using total force reads 10.09 N after 12 s. The surface receives only **4.56 N** of normal force. Projecting the same kind of signal onto the surface normal brings that force to **9.996 N**.

That correction depends on knowing the surface direction. A 5° error toward the sideways load reduces the steady normal force to **9.25 N**. I checked the predicted bias across 21 angles and three signed loads.

## Reproduce the results

Each notebook includes the derivation, runnable code, plots and numerical checks. GitHub displays the saved outputs. To run locally, download the repository and run these commands in its folder with Python 3.12 in a virtual environment.

```sh
python -m pip install numpy matplotlib jupyterlab
python -m jupyter lab
```

Open either notebook and select **Restart Kernel and Run All Cells**. No external data is needed.

The English notebooks extend the group exercises with a command interval sweep, a surface angle sensitivity test and independent checks. All reported values come from simulations. Neither model includes hardware measurements.

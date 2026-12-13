# Linear algebra for robot control

**Seokhee Han** · [01 Arm motion](01-jacobian.ipynb) · [02 Force feedback](02-contact-force.ipynb) · [03 Null space](03-null-space.ipynb)

I organize a linear algebra study group. Each exercise starts with a question you can explore by picturing a robot at work. Will a glue nozzle dip? Can a sanding pad report the right force while pressing too lightly? The first two notebooks extend those exercises. The third follows up on our discussion of how much freedom a robot has when its tool must stay in place.

## [Can the elbow move while the tip stays on a mark?](03-null-space.ipynb)

Try keeping a fingertip on the wall and moving your elbow. Now add a constraint. Can you keep your finger pointing in the same direction, too?

![Three-link arm changing posture beside a post. Clearance grows from 34.5 to 70.9 mm over one simulated second.](clearance.png)

In this planar model, three joints give the arm one free direction when only the tip’s two coordinates are fixed. Projecting the elbow command into the Jacobian’s null space and correcting drift **more than doubles clearance** in one second. With 10 ms updates, peak sampled tip error stays below 0.01 mm.

**What the plot leaves out.** The tool turns 9.5°. Constraining its direction as well removes the last free motion at the starting pose. Even with direction free, a hypothetical shoulder limit would rule out the trajectory after 0.53 s.

[Open the experiment](03-null-space.ipynb) to compare three controllers, test five update intervals and check the Jacobian against finite differences.

## Two study group exercises

| Question | What changes in the simulation? | Result |
| --- | --- | --- |
| [01 · Why does the nozzle drift?](01-jacobian.ipynb) | Recompute joint speeds every 100 ms instead of once per second during a 10 s stroke. | The final drop falls from **8.09 to 0.81 mm**. |
| [02 · How hard is the pad pressing?](02-contact-force.ipynb) | Use the force component perpendicular to the surface in place of the total magnitude. | With a 9 N sideways load, normal force at 12 s rises from **4.558 to 9.996 N**. |

![Simulated nozzle drift by command interval and pad force under two feedback rules.](results.png)

The first notebook checks the path against a circular arc. The second asks what happens when the controller estimates the surface direction incorrectly. A 5° tilt toward the sideways load leaves **9.25 N** of steady normal force even when the controller reports 10 N.

## Run the notebooks

GitHub shows the saved plots, calculations and checks. All three examples use idealized simulations with synthetic inputs. No hardware or external datasets are required.

Download this repository and run the following in its folder with Python 3.12 in a virtual environment.

```sh
python -m pip install numpy matplotlib jupyterlab
python -m jupyter lab
```

Open any notebook and select **Restart Kernel and Run All Cells**. Each one runs independently.

The English adaptations, simulation extensions and numerical checks were developed with AI assistance.

# Where did the run first go wrong?

I’m Shubham Verma. I work on tools for understanding how AI systems behave over time.

Two runs can end with the same wrong answer for different reasons. In one, the model picked the wrong tool. In the other, it picked the right tool and ignored what came back. I want to see the exact step where those paths split.

### What I’m working on

How little do we need to record during a run to explain a failure later? I’m exploring how small, independent checks can catch a change in behavior while keeping the cost of monitoring low.

### Open experiments

**[Runtime Assurance Lab](https://github.com/ZX7-Labs/runtime-assurance-lab)**  
Can an independent check tell when a workload report disagrees with the plan? The [offline tests](https://github.com/ZX7-Labs/runtime-assurance-lab/blob/main/docs/CLAIMS_AND_BASELINES.md) cover simulated cases. Live GPU behavior is still an open question.

**[ProcureLens](https://github.com/ZX7-Labs/ProcureLens-Explainable-Federal-Procurement-Anomaly-Intelligence)**  
A contract can look expensive in one group and ordinary in another. The [comparison method](https://github.com/ZX7-Labs/ProcureLens-Explainable-Federal-Procurement-Anomaly-Intelligence/blob/main/docs/methodology.md) shows which federal awards count as peers and why that choice matters.

**[Editable 3D scenes](https://github.com/ZX7-Labs/Zx7-creative-studio-)**  
A render is only one view of a scene. The [Blender workflow](https://github.com/ZX7-Labs/Zx7-creative-studio-/blob/main/docs/architecture.md) keeps the scene editable so you can move a light, change the camera, or pick up an interrupted job.

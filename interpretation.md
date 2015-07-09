## A quick profile analysis  
  
This walkthrough is intended to highlight some of the key insights that can be obtained from a Torque3D profiler dump. For the analysis, I will be using the [Pacific demo profiler output](http://torque3d.wdfiles.com/local--files/communityproject%3Aperformance%3Aprofiling-and-optimisation/profilerDumpToFile241587.txt) from [Torque3D.org](http://www.torque3d.org).

### 1) Global overview  
  
Visualizing the callgraph using the command  
`torqueProfTool.py profilerDumpToFile241587.txt | gprof2dot -f json | xdot -`  
gives a call graph similar to the following  
[![pacific call graph](images/pacific_full_thumb.png)](images/pacific_full.png?raw=true).  
  
The graph as two main branches, the simulation branch which is rooted on ProcessTimeEvent, and the rendering branch which is rooted on CanvasRenderControls.  
![Main Branches](images/main_branches.png)  
  
We can see straight away that the engine is spending most of its time (84%) in the rendering pipeline, with only 15% of the time spent processing the simulation.  
  
The metrics for this profiler dump are:  
```
ticks: 3343
renders: 3343
max framerate: 31.25
```
  
This is interesting, as we see that the number of simulation ticks and the number of renders are equal, indicating that the engine rendered one frame per tick over the profiled period. We know that the simulation runs at a tick rate of 32ms per tick, so a frame must have taken at least 32ms to render.  
  
As the engine cannot perform multiple ticks per frame, this tells us that the simulation would not tick at the intended frequency if it is delayed by rendering.  
  
### 2) Rendering branch  

We can examine the rendering branch in more detail by re-rooting the graph at CanvasRenderControls:  
`torqueProfTool.py profilerDumpToFile241587.txt -r CanvasRenderControls | gprof2dot -f json | xdot -`  
  
[![rendering graph](images/pacific_CanvasRenderControls_thumb.png)](images/pacific_CanvasRenderControls.png?raw=true).

We can see that ShadowMapPass_render is responsible for ~65% of the rendering time.  
![ShadowMapPass detail](images/shadowMapPass.png)  
  
We can also see that ~90% of the cpu time was spent within functions called by Scene_renderObjects.  
![Scene_renderObjects](images/renderObjects.png)  

Re-root the graph at Scene_renderObjects to get a clearer view:  
`torqueProfTool.py profilerDumpToFile241587.txt -r Scene_renderObjects | gprof2dot -f json | xdot -`

[![rendering graph](images/pacific_Scene_renderObjects_thumb.png)](images/pacific_Scene_renderObjects.png?raw=true).  
  
A large amount of time was spent preparing the render instances for forest items.  
![forest rendering](images/forestRender.png)  
The remaining time was spent performing the actual render pass (RenderPassManager_Render), which includes the rendering of the forest item render instances.  
![RenderPassManager](images/renderPassManager.png)  
  
  
The low framerate therefore appears to be due to the rendering of shadows for a large number of forest items.  
  
## 3) Simulation branch  
Re-root the graph at ProcessTimeEvent to get a clearer overview of the simulation:  
`torqueProfTool.py profilerDumpToFile241587.txt -r ProcessTimeEvent | gprof2dot -f json | xdot -`  
[![rendering graph](images/pacific_ProcessTimeEvent_thumb.png)](images/pacific_ProcessTimeEvent.png?raw=true)  
  
Approx. 70% of the simulation time was spent within the Bullet physics system.
![Bullet Physics](images/bulletPhysics.png)  
While the simulation load probably had little effect on framerate compared to render load in this case, it is interesting that the processing time for a player (Player_ProcessTick) was around 7% of the simulation time. The load due to the physics system was equivalent to that of 10 additional players. 

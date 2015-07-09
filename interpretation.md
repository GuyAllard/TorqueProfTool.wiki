## A quick profile analysis  
  
This walkthrough is intended to highlight some of the key insights that can be obtained from a Torque3D profiler dump. For the analysis, I will be using the [Pacific demo profiler output](http://torque3d.wdfiles.com/local--files/communityproject%3Aperformance%3Aprofiling-and-optimisation/profilerDumpToFile241587.txt) from [Torque3D.org](http://www.torque3d.org).

### 1) Global overview  
  
Visualizing the callgraph using the command  
`torqueProfTool profilerDumpToFile241587.txt | gprof2dot -f json | xdot -`  
gives a call graph similar to the following  
[![pacific call graph](images/pacific_full_thumb.png)](images/pacific_full.png?raw=true).  
  
The graph as two main branches, the simulation branch which is rooted on ProcessTimeEvent, and the rendering branch which is rooted on CanvasRenderControls.  
![Main Branches](images/main_branches.png)  
  
We can see straight away that the engine is spending the majority of its time (84%) in the rendering pipeline, with only 15% of the time spent processing the simulation.  
  
It is therefore likely that for this scenario, any performance issues are associated with bottlenecks in the rendering pipeline.  
  

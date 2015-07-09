## A quick profile analysis  
  
This walkthrough is intended to highlight some of the key insights that can be obtained from a Torque3D profiler dump. For the analysis, I will be using the [Pacific demo profiler output](http://torque3d.wdfiles.com/local--files/communityproject%3Aperformance%3Aprofiling-and-optimisation/profilerDumpToFile241587.txt) from [Torque3D.org](http://www.torque3d.org).

### 1) Global overview  
  

### 2) Rendering branch  


  
## 3) Simulation branch  
Re-root the graph at ProcessTimeEvent to get a clearer overview of the simulation:  
`torqueProfTool.py profilerDumpToFile241587.txt -r ProcessTimeEvent | gprof2dot -f json | xdot -`  
[![rendering graph](images/pacific_ProcessTimeEvent_thumb.png)](images/pacific_ProcessTimeEvent.png?raw=true)  
  
Approx. 70% of the simulation time was spent within the Bullet physics system.
![Bullet Physics](images/bulletPhysics.png)  
While the simulation load probably had little effect on framerate compared to render load in this case, it is interesting that the processing time for a player (Player_ProcessTick) was around 7% of the simulation time. The load due to the physics system was equivalent to that of 10 additional players. 

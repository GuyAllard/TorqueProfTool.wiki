## A quick profile analysis  
  
This walkthrough is intended to highlight some of the key insights that can be obtained from a Torque3D profiler dump. For the analysis, I will be using the [Pacific demo profiler output](http://torque3d.wdfiles.com/local--files/communityproject%3Aperformance%3Aprofiling-and-optimisation/profilerDumpToFile241587.txt) from [Torque3D.org](http://www.torque3d.org).

### 1) Global overview  
  
Visualizing the callgraph using the command  
`torqueProfTool profilerDumpToFile241587.txt | gprof2dot -f json | xdot -`  
gives a call graph similar to the following  
[![pacific call graph](images/pacific_full_thumb.png)](images/pacific_full.png?raw=true)  

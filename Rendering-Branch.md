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
  
[Next: Simulation Branch](Simulation Branch)
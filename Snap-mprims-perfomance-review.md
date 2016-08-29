1. Num of Heuristics: 20   
   Snap mprims: Full Body(radius 3x) and Base    
   Tuck and untuck mprims disabled    
   Result: Much worse. No improvement.    

2. Heuristics: Default set   
   Snap mprims: Full body (radius 3x for base_x_y and 15x for yaw)     
   Planner: DTS Plus   
   eps: 20    
   Result: Worse than baseline dts_focal but restricting yaw improves wrt dts_plus.    

3. Heuristics: Default set   
   Snap mprims: Full body (radius 3x for base_x_y and 15x for yaw) and Base snap (radius 30)
   Planner: DTS Plus   
   eps: 20    
   Result: Worse than [2]
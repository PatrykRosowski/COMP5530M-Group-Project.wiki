# Tuesday 10th March, 10:00-11:00

## Done

Tom:

Ungku:

Patryk:

Srinath:
- Research into output graph: 'making entirely new transport network' vs 'adding 1 or 2 new routes'

Matthew:

## Discussion

<img alt="image" src="https://github.com/user-attachments/assets/28106e59-e2fc-4402-ac8b-66adb56e93be" />

-> The bottom part of the whiteboard shows the current capabilities of our software. <br>
-> This repeatedly calls function "compute_least_eccentric_path", which outputs 1 new route. <br>
-> This function is reusable for generating a path between 2 user/randomly generated points. 

-> The left and centre of the board details the user story. <br>
-> The landing page allows users to select a city/town, which takes them to a page displaying the existing routes. <br>
-> A button next to the graph will provide users the option to upload a custom route (or alternatively generate one from 2 inputted points). <br>
-> The UI will allow the policy maker to choose which existing routes to keep or remove from the proposed network (as well as the newly uploaded route). <br>
-> The resulting network graph will be tested on with respect to the existing network, and results such as mean travel time, best-case cost and worst-case cost will be displayed for the policy maker to evaluate their proposed network.

-> The right side of the whiteboard gives a short description of the solution testing. <br>
-> Each mode of transport has it's own weight (travel time) as well as a cost applied to it (which is beneficial for punishing walking or changing transport, etc). <br>
-> The solution uses all possible types of edges (busses, walking paths, trams if implemented) to search for the optimal path and applying cost respectively.

## Next Steps

Tom:

Ungku:

Patryk:

Srinath:
- Walking paths
- Multimodal graph (bus+walk)
- Solution testing-algo (djikstra or a* search)

Matthew:
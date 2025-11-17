# Wednesday 12th November, 10:00-11:00

## Done
Tom:


Ungku:
* Implementation of algorithm

Patryk:
* Proposal for the component/module architecture

Srinath:
* Proposal for a formalisation (discussed and collectively decided in the meeting)
* Additional research
* Working on prototype graph creation with Tom

Matthew:
* Reviewed psuedocode and performed related calculations.

## Discussion

* https://osmnx.readthedocs.io/en/stable/user-reference.html#osmnx.routing.shortest_path - return openstreetmaps nodes which it needs to travel in order to find shortest path between origin-dest

* UI can take a map and an array of coordinates, which can be passed to the front end to draw the route over the map (using openstreetmaps)

* Route planning for Minimum Viable Product can focus initially on suggesting a route from a user-chosen starting and ending point. <br>Further scope can be to suggest an optimal route reducing latency in the entire graph

* Problem formalisation:
    - Entire project can be split into 2 main parts which function independently - Graph creation and Algorithms
    - Other parts such as UI and fully implemented backend contribute towards the Minimum Viable Product of our project
    - Graph creation is defining of vertices, generation of edges, weighting the edges, formatting this data structure to be passed to other modules of code. <br>Current focus: edge weights and correspondingly defining latency
    - Algorithm creation focusses on (i) Shortest path algo (from start node to end node) via transport, and (ii) Route suggestion algo (with user input of start and end vertices, or alternatively best suggested route to reduce latency in the entire graph). <br>Current focus: pseudocode for algorithms, applying them to prototype graph

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/cb17af98-4ffb-49f8-873a-8b908cdb9dc7" />
<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/07b2c95e-2772-4603-b5a9-531237c75305" />


## Next Steps

Tom:
* Document data folder
* Correct weightings for bus graph from distance to time

Ungku:
* Complete and extend pseudocode
* Figure out way to translate our generated graph to real life road networks

Patryk:
* Extend the pseudocode to allow for:
    - User input that defines the start and end of specific transport lines
    - Translating our existing algorithm's results into paths that use real roads, to be displayed to the user. 

Srinath:
* Correct weightings for bus graph from distance to time
* Final formalisation of problem definition, and submitting a this document to group and Dr. Dibyayan before next meeting
* Looking into Scoping Document

Matthew:
* Investigate whether there is a theoretical approach to reduce the running time


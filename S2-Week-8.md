## Tuesday 17th March, 10:00-11:00

## Done

Tom:

Ungku:

Patryk:

Srinath:
- Walking paths implemented (currently using direct Euclidian distance to filter generation radius)
- Multimodal graph full acquired (generating bus graph and using a separate function to generate all possible walking paths)
- Exporting Multimodal graph (as a pickle file), beneficial for multiple usage even outside graph-generation
- Solution testing algorithm: weighted A* search fully implemented
- Cost function for testing algorithm completed
- Mapping of multimodal graph completed
- Mapping of solution graph (for visual intuition/verification of solution) completed

Matthew:

## Discussion

<img alt="image" src="https://github.com/user-attachments/assets/96e1220b-78b9-422b-96ae-2b6d204d20cc" />

Current solution inputs the graph, starting node and destination node all as type AccessNode; <br>
-> Right side of the whiteboard shows how each AccessNode stores edges within attribute AccessNode.Nearby <br>
-> This is done using a tuple of (AccessNode, mode_of_transport, transport_route_id)

The rest of the whiteboard is rough work of how the solution will input the 2 random points (from heatmap data), include them as AccessNodes in the graph, and only then generate walking paths <br>
Note: this is done because the randomly generated input coordinates are not bus stops, and hence are disconnected from the transport network. Upon adding them as (disconnected) AccessNodes to the transport graph, then the walking-path generation will be made to ensure possible walking paths are generated from the start and end points to nearby bus stops.

## To Do Before Deadline
* Add trams to the mode of transport
* Frontend development
* Report
* Walking paths
* Cost function
* Comparisons to Existing Routes

## Next Steps

Tom:
- Work on generating edge-weights for walking paths

Ungku:

Patryk:

Srinath:
- Work on generating edge-weights for bus/road travel

Matthew:
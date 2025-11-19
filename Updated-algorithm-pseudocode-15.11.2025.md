<details>
<summary><strong>Changes in This Version</strong></summary>

- **Added optional user-defined endpoints for transport lines.**
  - New dictionary `user_line_endpoints`, accepted as input, allows specifying `(A, B)` for any `line_id`.
  - Transport lines that are not included in `user_line_endpoints` use randomly generated endpoints.

- **Updated the structure of `modes`.**
  - `modes` now maps each transport mode to a list of explicit line IDs (e.g., `"bus_1"`).
  - Replaces the previous integer count per mode, where integer specified the number of lines.

- **Revised candidate-storage structure.**
  - `all_line_candidates[mode]` is now a dictionary keyed by `line_id`.
  - Supports the new `modes` structure and simplifies configuration processing.

- **Renamed and clarified the MESP-like path function.**
  - `compute_mesp` renamed to `compute_least_eccentric_path`.
  - Now explicitly documented as a MESP-inspired method with fixed endpoints.
  - The original name was misleading, as the classic MESP problem does not use pre-defined start and end points.

- **Introduced the street-level graph `G_street`.**
  - Passed into `main()` to support generation of polylines representing paths that use real-world streets.
  - `Definitions and assumptions` updated to require node mapping between `G` and `G_street`.

- **Extended `main()` to produce visualisation output.**
  - Added a call to `translate_config_to_map_paths(G_street, best_config)` at the end.
  - `main()` now returns `(best_config, best_latency, map_output)`.

- **Added a placeholder function for translation between a proposed transport network config and a real-world map.**
  - `translate_config_to_map_paths` defined as a black-box due to my lack of familiarity with NetworkX and Leaflet.
</details>

<details>
<summary><strong>Definitions and assumptions</strong></summary>

-	`G` = a directed graph of vertices (existing public transport stops) and edges (connections between stops, with weights representing time of travel).
- `G_street` = a separate street-level graph (e.g. built using OSMnx) used to translate
  abstract network paths into real road polylines for map display. It is passed into main()
  so that the final configuration can be rendered visually on the frontend.
-	Nodes have attributes: "id", "gps", "line", "mode" (mode of transport).
-	Edges have attribute: "travel_time" (in minutes).
-	`modes` = a dictionary where keys are transport modes and values are lists of line IDs for that mode. For example: {"bus": ["bus_1", "bus_2"], "tram": ["tram_1"]}.
-	`N` = number of candidate route options per line
-	`M` = number of origin-destination pairs to test per configuration
-	`A` = start of a candidate route for a given transport line
-	`B` = end of a candidate route for a given transport line
-	`X` = minimum distance between A and B for any route candidate
-	Transfer penalty occurs when switching to/from a different line or mode of transport, or to/from walking, for example:
    * From one bus line to another
    * From bus line to a tram line
    * From tube line to walking etc.
-	A* pathfinding comes from the rustworkx library and we customise it with our own cost function
-	When testing each network configuration, origin/destination (OD) pairs for commuters are chosen from existing nodes rather than random GPS coordinates:
    * If start and stop were chosen from random GPS coordinates, the maximum latency found would be dependent on luck when running a random number generator. This would not accurately represent the maximum latency in a given network configuration. Hence, start and stop should be nodes.
-	The original paper on [Yen's k-shortest-path algorithm](https://en.wikipedia.org/wiki/Yen%27s_algorithm) (used in the compute_least_eccentric_path() function) can be found [here](https://people.csail.mit.edu/minilek/yen_kth_shortest.pdf)
- `user_line_endpoints` (optional) = a dictionary where each key is a line_id (e.g. "bus_1")
  and each value is a tuple (A, B), where A and B are node IDs in G that define the start and
  end of that transport line. If a given line_id is not present in this dictionary, A and B
  for that line are selected randomly. Validation that the user either supplies both
  A and B or none is assumed to happen outside this pseudocode (e.g. in the business logic component).
- It is assumed that each node in `G` that appears in a candidate path can be mapped
  to a corresponding node in `G_street`.
</details>

<details>
<summary><strong>Things to potentially keep in mind for later versions</strong></summary>

- Points `A` and `B` may have to be limited to specific parts of the city with a larger population 
- We may have to limit which parts of the city the path can go through so that we don't get an unnecessary overlap between two different lines
- For larger values of N, we cannot evaluate every single network configuration, so we will eventually have to use some approximation algorithm within the `generate_network_configurations()` function
- When checking the eccentricity of a candidate path for a specific transport line, we might have to pre-process the nodes list and limit them to only the most important landmarks. For a high number of nodes, path searching between all nodes and the candidate path may take a huge amount of time and memory. But for small MVP, we can stick to running Dijkstra for all nodes.
- Similarly, when running `compute_least_eccentric_path()`, we may eventually want to limit the nodes from which a path's eccentricity is measured only to neighbouhoods that are most important for a specific transport line.
- The current version of the `compute_least_eccentric_path()` function is highly unoptimised and will require more work to reduce its time complexity. 
</details>

## Pseudocode

### main()

```
function main(G, G_street, modes: dict, N, M, X, Y, user_line_endpoints=None):
    all_line_candidates = {} 

    for mode in modes:
        all_line_candidates[mode] = {}

        for each line_id in modes[mode]:
            line_candidates = []

            for i in 1 to N:
                if user_line_endpoints is not None and line_id in user_line_endpoints:
                    (A, B) = user_line_endpoints[line_id]
                else:
                    (A, B) = select_random_nodes(G, X, mode)
                path = compute_least_eccentric_path (G, A, B)
                line_candidates.append(path)
            all_line_candidates[mode][line_id] = line_candidates

    all_network_configurations = generate_network_configurations(all_line_candidates)

    best_latency = infinity
    best_config = None

    for config in all_network_configurations:

        od_pairs = generate_od_pairs(G, config, M, Y)
        max_latency = 0

        for (origin, destination) in od_pairs:
            path = rustworkx.astar_shortest_path(G, origin, destination, edge_cost_fn, estimate_cost_fn)
            latency = calculate_path_latency(G, path, transfer_penalty)        
    
            if latency > max_latency:
                max_latency = latency

        if max_latency < best_latency:
            best_latency = max_latency
            best_config = config

    map_output = translate_config_to_map_paths(G_street, best_config)
    return best_config, best_latency, map_output

```

### select_random_nodes()

```
function select_random_nodes(G, X, mode):
    valid_pairs = []

    for each node A in G.nodes:
        if G.nodes[A]["mode"] != mode:
            continue

        for each node B in G.nodes:
            if A ≠ B and G.nodes[B]["mode"] == mode and distance(A, B) ≥ X:
                valid_pairs.append((A, B))

    index = random_integer(0, length(valid_pairs) - 1)
    return valid_pairs[index]
```

### compute_least_eccentric_path()

```
function compute_least_eccentric_path(G, A, B):
'''
Given fixed endpoints A and B, this function selects the path between A and B
(from a small set of candidate shortest paths) that minimises the eccentricity
of the path. This is a MESP-inspired variant with predetermined endpoints.
'''

    k_paths = yen_k_shortest_paths(G, A, B, k=5) 

    min_eccentricity = infinity
    best_path = None

    for path in k_paths:
        eccentricity = 0
        for node in G.nodes:
            distance = shortest_distance_to_path(G, node, path)
            if distance > eccentricity:
                eccentricity = distance
        if eccentricity < min_eccentricity:
            min_eccentricity = eccentricity
            best_path = path

    return best_path
```

### shortest_distance_to_path()

```
function shortest_distance_to_path(G, node, path):
'''
Ideally, this function should be improved at some point. It is highly inefficient and creates a bottleneck in terms of time complexity.
'''

    min_distance = infinity
    for each path_node in path:
        # shortest_path_length can be any pathfinding algorithm in this draft version
        distance = shortest_path_length(G, node, path_node)
        if distance < min_distance:
            min_distance = distance
    return min_distance
```

### generate_network_configurations()

```
function generate_network_configurations(all_line_candidates):
'''
Since this is an NP-hard problem, we will eventually need to modify this function, as we cannot be checking every combination of lines possible, for multiple modes and large values of N
'''
    # Create all network combinations by picking one candidate per line per mode
    # all_line_candidates[mode][line_id] is the list of candidate paths for that line
    return cartesian_product_of(all_line_candidates[mode][line_id] for each mode and line_id)
```

### generate_od_pairs()

```
function generate_od_pairs(G, config, M, Y):
'''
Generates origin/destination pairs representing potential commuter paths when testing the maximum latency of a given network configuration. 
'''

    covered_nodes = get_nodes_covered_by_config(config)
    all_nodes = list(G.nodes)

    # First draft assumes that a start is always on one of the generated transport lines
    # This way we eliminate walking-only paths
    # More complex ways of ensuring that at least one edge is non-walking are quite computationally expensive when both start and end are not connected to public transport edges
    start_nodes = list(covered_nodes)
    end_nodes = list(G.nodes)

    od_pairs = set()

    for each start in start_nodes:
        for each end in end_nodes:
            if start ≠ end and distance(start, end) ≥ Y:
                od_pairs.add((start, end))
                if length(od_pairs) == M:
                    return list(od_pairs)

    return list(od_pairs)
```

### get_nodes_covered_by_config()

```
function get_nodes_covered_by_config(config):
    nodes = set()
    for mode in config:
        for line in config[mode]:
            for node in line:
                nodes.add(node)
    return nodes
```

### edge_cost_fn()

```
function edge_cost_fn(edge_data):
    return edge_data["travel_time"]
```

### estimate_cost_fn()

```
function estimate_cost_fn(start, goal):
    start_coord = G.nodes[start]["gps"]       # assume GPS is (lat, lon)
    goal_coord = G.nodes[goal]["gps"]

    distance = straight_line_distance(start_coord, goal_coord)
    # For a heuristic to be admissible in A*, the estimated cost of getting to the goal must never overestimate the actual cost. Because of it, we should pick the average_speed to be equal to or less than the walking speed.
    return distance / average_speed
```

### translate_config_to_map_paths()
```
function translate_config_to_map_paths(G_street, config):
    '''
    Placeholder: converts the abstract network configuration 'config'
    into a list of polylines using G_street.
    '''
    return map_output
```
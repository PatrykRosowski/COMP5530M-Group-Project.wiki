This page outlines the initial proposal for our algorithm, discussed during the team meeting on the 29th October 2025:

***

In this example, we assume the following:
-	We have two bus lines called B1 and B2
-	Nodes represent existing bus stops (introduction of new ones is currently out of scope)
-	Directed edges represent roads
-	Variables N, M and X are positive integers that we can define at some point in the future

The algorithm:
1)	Randomly select a start and an end point for B1 (points A and B), such that:
    *  Points are distanced from each other by at least X metres
    *  Optional: Each point is in a specific area of a city, defined through GPS coordinates and/or population density
2)	Find the Minimum Eccentricity Shortest Path (MESP) between points A and B, using an approximation algorithm
3)	Repeat steps 1 and 2, N times, to obtain N different MESPs for B1
4)	Repeat steps 1 – 3 for line B2
5)	This gives us N2 possible combinations of obtained MESPs. i.e. possible configurations of the public transport network involving B1 and B2. 
    *  There are ways to avoid dealing with combinatorial explosion from step 6 onwards:
        *  Limit the size of N
        *  Use random sampling (e.g. only N/2 pairs of MESPs are considered)
        *  Use greedy pairing
            *  Pick B1 route with lowest MESP eccentricity or max latency
            *  Greedily select the best B2 route that, when combined with B1, gives lowest max latency
        *  Use a genetic algorithm
            *  Start with a smaller population of random B1 + B2 MESP combinations
            *  Run for several generations and evaluate their fitness (latency)
6)	The following example steps assume that N is a small integer, so we can analyse every single network configuration. 
7)	Choose one configuration to start with.
8)	Generate, M random origin-destination (OD) pairs representing where commuters might start and end, while traveling across this network:
    *  Start and end must be existing bus stops. If they are random GPS coordinates, the comparison between different network configurations' max. latencies would be affected by how lucky they get with a random start/end coordinate assignment.
    *  Make sure that none of the OD pairs share the origin AND the destination with another pair, to avoid unnecessary duplicates
    *  Our strategy for selecting origin and destination can be:
        *  Option A: only start and end at bus stops
        *  Option B: Start at random GPS locations (can walk to/from a bus stop)
9)	Run A* (or another search algorithm) on each OD pair to find the shortest path from the origin to the destination, using this specific network configuration
10)	Apply a transfer penalty to each OD path that was found
    *  Transfer penalty occurs when a person must walk between different bus lines (or different modes of transport in future versions of the algorithm). 
    *  Exact penalty needs to be defined and justified later.
    *  Acceptable walking distance and its impact on the penalty TBD.
11)	Find the maximum latency among all OD pairs, where latency involves the time taken and the transfer penalty (exact calculation formula TBD). 
12)	Store the following data:
    *  Name of configuration
    *  Arrays representing the routes for B1 and B2.
    *  Maximum latency
13)	Repeat steps 8 – 12 for every network configuration that we are checking.
14)	Choose the configuration where the maximum latency was the smallest
15)	Compare it to the existing routes for B1 and B2 and provide data that the user can act upon when making city planning decisions.


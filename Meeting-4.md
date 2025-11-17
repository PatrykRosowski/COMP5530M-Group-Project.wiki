# Wednesday 5th November, 10:00-11:00

## Done
Tom:
* Extracted access node data, filtered out bus stops for West Yorkshire
* Transformed access node data into usable graph object
* Currently edges are decided by distance (~333m)
* Added meeting notes to Wiki
* Creating data extraction architecture, module files for easy plug-in.

Ungku:
* Implementing front end map display

Patryk:
* Written the initial pseudocode for our algorithm
* Started looking into architectural decisions for our software

Srinath:
* Attempt at formalisation of the topic
* Background research (public transport modelling, MESP and eccentrisity)

Matthew:

## Discussion

* Discussed Matthews ideas of translating longitude and latitude into a usable topology.
* Trying to solve MESP on a weight directed graph - Dibyayan said this isnt something he knows about.
* Moving forwards from MESP algorithm onto ones like Yens algorithm.
* Try to look at bot realism and graph theory in the project:
  * When generating a graph is our algorithm actually performing optimally?
  * Need to show we have thought about performance.
  * Does algorithm work for all graphs?
  * Need to justify each component of the project.

## Next Steps

Tom:
* Finish graph edges through nearby neighbours, make each relation bi-directional.
* Format graph output using `networkx`.
* Test graph generation.

Ungku:
* Complete front end map display
* Start writing the pseudocode into real code

Patryk:
* Improve the peudocode for `compute_mesp()` to improve its time complexity
* Refactor the pseudocode to accept extra input that allows users to specify the start and end point/region for a specific line
* Continue looking into the overall architecture and UML diagrams

Srinath:
* Rigorous formalisation of problem statement
* Assistance with graph creation, and analysis on best method to define the graph (vertices, edges, latency)

Matthew:



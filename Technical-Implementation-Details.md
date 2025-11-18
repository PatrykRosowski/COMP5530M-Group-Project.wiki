# Overview

The implementation is built using client-server web application architecture which consists of two main components:
1. A backend server implemented in Python Flask that performs the graph modelling, data integration and route calculation via a REST API.
2. A frontend implemented in React to display the route calculated in a user friendly way.

## Tech Stack

The following technologies were chosen for our implementation. Decisions are not yet finalised.
### Backend
- Python 3.x
- Flask : A lightweight framework for creating RESTful API
- OSMnx : A Python library used in acquiring data from OpenStreetMap and modelling retrieved data (uses networkx as its foundation for graphs)
- Networkx : A Python library used for graph construction, manipulation and analysis
- Rustworkx : A faster, high-performance library for graphs and network. Alternative to networkx if performance is concerned, might need modification to work with OSMnx or custom function to work with OpenStreeMap

### Frontend
- ReactJS
- LeafletJs : An open source mapping library for rendering map tiles and overlaying custom geospation data

### Interface
- REST API via JSON : A standard and stateless communication protocol to decouple the frontend and backend

### Routing Engine
In order to translate the public transport subgraph to a real world map, we need a routing engine to find the way between each nodes. Several routing engine are being considered.
- [OSRM](https://project-osrm.org/): Online webserver written in C++ but must work around the rate limit (5 seconds per request)
- [Graphhopper](https://github.com/graphhopper/graphhopper): Local webserver written in Java, public transport routing option available
- [Valhalla](https://github.com/valhalla/valhalla): Local webserver written in C++, multi modal routing support

## System Architecture

## API Server

## Frontend Implementation

## Known Limitations 

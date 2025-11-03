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

## System Architecture

## API Server

## Frontend Implementation

## Known Limitations 

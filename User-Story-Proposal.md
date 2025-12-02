1. The user opens the web application and sees a map showing the default area.
2. A dropdown allows choosing from a small set of predefined maps (optional for MVP).
3. The user may define their own bus line by:
   - Entering stop codes into text boxes, or
   - Clicking on stops directly on the map (optional enhancement)
4. The user clicks `Run Algorithm`.
5. The frontend sends a request to the backend with:
   - The selected map identifier, and
   - Optional user-provided start/end stop selections
6. The backend:
   - Loads in a pre-built graph for the selected area,
   - Runs the algorithm that generates an optimised transport network configuration
   - Returns:
     - The chosen network configuration, and
     - The resulting maximum latency
7. The frontend renders the generated bus lines on the map and displays the latency value.
8. The user may click `Save Results` to store them (latency, vertices, edges) on the server.
9. The user may click `Export Image` to save a screenshot of the current map view (optional)

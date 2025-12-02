# Wednesday 3rd December, 10:00-11:00

## Done
Tom:

Ungku:

Patryk:
- Wrote the proposal for a user story
- Looked into whether it's possible to take screenshots of results in React + Leaflet front end

Srinath:

Matthew:

## Discussion

**Screenshots of results:**
We can support saving a screenshot of the final results, but since our UI runs entirely in the browser (React + Leaflet), the backend can’t capture the map view directly like Tkinter could. Instead, we could use a small JavaScript library on the frontend (e.g. html2canvas, dom-to-image) or a Leaflet plugin like leaflet-simple-map-screenshoter, to take a snapshot of the map container and convert it into a PNG. Once we have the image, we can either let the user download it straight to their computer or send it to a Flask endpoint to store it on the server. 

## Next Steps

Tom:
* Scope: Project schedule onwards

Ungku:
* Scope: Deliverables

Patryk:
- Scope: Aims and Objectives

Srinath:
- Scope: Introduction

Matthew:


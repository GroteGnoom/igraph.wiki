Create a web application that can be used to edit graphs interactively. The minimal goal is to include minimal editing capabilities: adding/removing vertices and edges, labels, and to connect the application to either R/igraph or python-igraph via websockets. The connection can be used to generate layouts, calculate properties of the network, etc.

The ultimate goal is to have a nice hassle-free API for all editing operations, in a web app can works both alone, and connected to a server (in R or Python).

The project includes designing and implementing the protocol for the communication between the client and the server. (Probably most of the time will be spent on the protocol, actually.)

The web application will use an existing framework for the visualization, e.g. [d3.js](http://d3js.org/) or [sigma.js](https://github.com/jacomyal/sigma.js)

Skills needed:
- Good JavaScript skills, also some modern client side JS framework like Angular JS or Ember.js.
- Websocket programming is good to have.
- R or Python programming skills, to write the server.
- git/github for version control.
- d3.js a potential plus, if the web app will be written in d3.js.

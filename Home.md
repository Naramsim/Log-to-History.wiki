## Welcome to the access-log-parser wiki!

Our access-log-parser is a tool that creates two beautiful graphs representing the user history on a specific website.

Here a demo:
* [Tree chart](https://mtgfiddle.me/tirocinio/pezze/)
* [Flow graph](https://mtgfiddle.me/tirocinio/pezze/flow.php)

As can be seen the graphs has been created with [D3](https://github.com/mbostock/d3), a powerfull graphics library.

## Requirements
To deploy correctly our tool the server must run a Linux distro and the following packages are required:
* PHP
* Python 2.7
* a web server that generates access logs (like Apache2, Nginx)


## Installing
* Clone this repository in a website folder

`git clone https://github.com/Naramsim/access-log-parser.git`
* Go in `main.py` and change the access log directory
* Navigate via browser to the index.php of flow.php contained in that folder

## How it works
Firstly a user must visit [index.php](https://github.com/Naramsim/access-log-parser/wiki/Tree-chart) or [flow.php](https://github.com/Naramsim/access-log-parser/wiki/Flow-chart) webpage, than PHP call a Python script named [main.py](https://github.com/Naramsim/access-log-parser/wiki/Python-script), this script generates two data files parsing the access log, when they are generated Javascript will load them and create the graph.
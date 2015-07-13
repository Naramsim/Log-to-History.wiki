## Welcome to the Log to History wiki!

Our Log to History is a tool that creates three beautiful graphs representing the user history on a specific website.

Here a demo:
* [Tree graph](https://mtgfiddle.me/tirocinio/pezze/)
* [Flow graph](https://mtgfiddle.me/tirocinio/pezze/flow.php)
* [Stack chart](https://mtgfiddle.me/tirocinio/pezze/stack.php)

As can be seen the graphs has been created with [D3](https://github.com/mbostock/d3), a powerfull graphics library.

## Requirements
To deploy correctly our tool the server must run a Linux distro and the following packages are required:
* PHP
* Python 2.7 with pip ( `sudo apt-get install python-pip` )
* a web server that generates access logs (like Apache2, Nginx)


## Installing
* Clone this repository in a website folder

`git clone https://github.com/Naramsim/access-log-parser.git` 

* Enter the folder and give main.py the permission to be executable and data to be writable by www-data

```shell
cd Log-to-History
chmod +x main.py
chmod 777 data/
```

* Install python requirements

`pip install -r requirements.txt`

* Go in `config.json` and change it accordingly to your website
* Navigate via browser to the index.php contained in that folder

## How it works
Firstly a user must visit a graph webpage(tree.php, flow.php, stack.php), he must choose a period to be analyzed, than PHP will call a Python script named `main.py`, this script generates a data file parsing the access log, when it is generated Javascript will load it and create the graph.
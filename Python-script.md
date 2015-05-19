## How it works

run-command example: `./main.py 2013/10/01:23:24:12 2015/07/01:22:32:00`

### General
The script accepts three arguments. The first one is the date to start scanning the access log, the second one is the ending date and the third shows which page we want to render(flow or tree).
After getting the arguments is loads the config.json file.
Then it loads the portion selected of the access log, using a regex it creates a list with log lines(requests).
Every request is itself a list built as follows:
 ```
Data : position
IP address : 0
datetime : 1
requested file : 2
status : 3
bandwidth : 4
referrer : 5
user agent : 6
```
Each request is then processed.
Finally a file is exported so the Javascript can access it.

### Tree
This script part builds the JSON needed by index.php(tree graph). The JSON has the following structure:
```
{
     "name": "root",
     "children": [
      {
       "name": "IP1",
       "children": [
        {
         "name": "first_page_requested",
         "children": [
          {"name": "first_page_requested_coming_by parent"},
          {"name": "second_page_requested_coming_by parent"},
          {"name": "third_page_requested_coming_by parent"},
          {"name": "forth_page_requested_coming_by parent"},
          {"name": "fifth_page_requested_coming_by parent"}
         ]
        },
```
The root has several children, one for each IP that has visited the site, every IP has several children, every children is a page seen by that specific IP, highlighting the bots.
The first children of every IP(upper one) contains the first page visited by that IP, and the children of that page are the pages visited coming by that first page.
To build this JSON the script iteratively creates the first level, the one for the IPs, and recursively creates the children of the IPs using the function `attach_node`.
So this JSON tree reconstruct the user history on a specific site.

### Flow
The flow part builds a TSV that will be read by flow.php page.
The TSV is built as follows:
```
name	ip	...	2140	2158	2183	2191
66.249.78.113	66.249.78.113	...	/confronto	/about		
66.249.78.124	66.249.78.124	...	/societa		/confronto	/about
```
Every line contains the IP and the pages a user was browsing at a certain time.
The script creates a list of dicts then converts it to a TSV.
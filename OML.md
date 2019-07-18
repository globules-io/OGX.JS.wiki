> OML, short for _Organix Markup Language_, is a JSON based markup language to create complex UI interfaces with OGX.JS. 

### Nodes
> OML is composed of JSON Nodes identified by a name of format _selector:Class_. A complete node looks like this

     {"someSelector:someClass":{
          [some properties for the class]
          [a possible node]
     }}      

> The selector part of the name of the node is the destination of the node on your page and Class is Object to be created at that location. 

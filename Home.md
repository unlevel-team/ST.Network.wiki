# SomeThings Network wiki!
Open source IoT network and framework...


## About ST Network 
The 'ST Network' is the part of the 'ST system' that defines how the information data is managed.

The definition of 'data channels' and 'binds' provide customizable net topologies that could change in real time.

The 'ST Network' also is used for interchange data and control messages between 'ST Nodes' and 'ST Server'.


> [SomeThings Engines](https://github.com/unlevel-team/ST.Engines) [(wiki)](https://github.com/unlevel-team/ST.Engines/wiki)
> 
> [SomeThings Node](https://github.com/unlevel-team/ST.Node) [(wiki)](https://github.com/unlevel-team/ST.Node/wiki)
> 
> [SomeThings Server](https://github.com/unlevel-team/ST.Server) [(wiki)](https://github.com/unlevel-team/ST.Server/wiki)
 

## How to

1. Install required NodeJS modules 
 `npm install`

2. Only sometimes... update required NodeJS modules 
 `npm update`

 `npm update --production` for production environments... 




### How to dev...

1. `npm run toES5` for transpile the ES6 code at `/lib` into ES5 at `/lib_es5`

2. `npm run jsDocs` for generate code documentation into `/jsdoc_out`


## Documents

* [SomeThings documents](http://unlevelteam.esy.es/st-docs/dev-docs/)  [(repo at bitbucket.org)](https://bitbucket.org/unlevel/st-documents)

* [SomeThings Network documents](http://unlevelteam.esy.es/st-docs/dev-docs/ST.Network/jsdoc_out/index.html) 




### Logic diagrams

* [ST Network class diagram](http://unlevelteam.esy.es/st-docs/dev-docs/ST.Network/ST_Network_ClassDiagram.PNG)


### COM messages 
Definition of protocol messages.

[ST Network DC Control sequence diagram](http://unlevelteam.esy.es/st-docs/dev-docs/ST.Network/Network_DC_Control_SeqDiagram.PNG)

[ST Network Bind Control sequence diagram](http://unlevelteam.esy.es/st-docs/dev-docs/ST.Network/Network_Bind_Control_SeqDiagram.PNG)


## References

* [MQTT is a machine-to-machine (M2M)/"Internet of Things" connectivity protocol. (mqtt.org)](http://mqtt.org/)

* [RFC 7252 Constrained Application Protocol (CoAP)](http://coap.technology/)

* [STOMP - The Simple Text Oriented Messaging Protocol](http://stomp.github.io/implementations.html)

* [AMQP - Advanced Message Queuing Protocol](http://www.amqp.org/)

* [DDS - The Proven Data Connectivity Standard for the Internet of Things](http://portals.omg.org/dds/)

* [LLAP](http://openmicros.org/index.php/articles/85-llap-lightweight-local-automation-protocol/297-llap-reference)

* [OMA LightweightM2M](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0)

* [SSI - Simple Sensor Interface protocol](https://en.wikipedia.org/wiki/Simple_Sensor_Interface_protocol)

* [P2413 - Standard for an Architectural Framework for the Internet of Things (IoT)](https://standards.ieee.org/develop/project/2413.html)

* [Websocket](http://websocket.org/)

* [X.509 - Digital certificates (cryptography)](https://en.wikipedia.org/wiki/X.509)

* [Elastic Network Interfaces (ENI) (docs.aws.amazon.com)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html)

* [universal Linux package (snapcraft.io)](http://snapcraft.io)

* [Disruption Tolerant Networking. Reliable Solar System Internet Connection (www.nasa.gov)](http://www.nasa.gov/content/dtn)

* [​COMMUNICATION PATTERNS FOR THE INTERNET OF THINGS (software.intel.com)](https://software.intel.com/en-us/articles/communication-patterns-for-the-internet-of-things)

## Related projects

* [socket.io-p2p](https://github.com/socketio/socket.io-p2p)

* [Freedom for node](https://github.com/freedomjs/freedom-for-node)

* [Device democracy - IBM IoT concept (ibm.com)](http://www-935.ibm.com/services/us/gbs/thoughtleadership/internetofthings/)

* [A visual tool for wiring the Internet of Things http://nodered.org (github.com)](https://github.com/node-red/node-red)

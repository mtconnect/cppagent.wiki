## Overview

MTConnect has supported the normative REST API since its inception in 2008. REST was chosen because it offered a simple way to interact with the Agent and provide a lightweight store-and-forward service that would allow for high-speed data transfer without any server sessi
on-related overhead. There is more information in the MTConnnect model documentation: [MTConnect Fundementals](https://model.mtconnect.org/#Package__EAPK_496E1978_22AF_4543_A020_4616FFC25649).

## REST APIs

The MTConnect agent is capable of producing a [Swagger](https://swagger.io) document providing all the information about the implemented protocol in the Agent: [mtconnect.json](https://github.com/user-attachments/files/20600274/mtconnect.json). The to access the document from any Agent post 2.0 you can use the following rest interface:

* `http://<ip>:<port>/swagger[?pretty=true]`
  * `pretty` formats the json document so it is easier to read
    * Default: `false`
  * Example: https://demo.mtconnect.org/swagger?pretty=true


# MTConnect – REST API

[[Swagger REST API Documentation]]




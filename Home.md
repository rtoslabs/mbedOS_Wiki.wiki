# RtosLabs Docker Setup process

We need to setup the Docker before doing any loraserver build.

* [Docker-composer](https://docs.docker.com/compose/install/)
* [Docker Setup](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

# RtosLabs lora-gateway-os build

* [Build Process](https://www.loraserver.io/lora-gateway-os/community/source/)

### NOTE: 
          
          Make sure the permission for all the lora-* projects folder have full read write permission xrw.
          chmod 0777 -R lora-*

### Image types

### lora-gateway-os-base

Provides the Semtech packet-forwarder and LoRa Gateway Bridge pre-installed including a CLI utility for gateway configuration.

### lora-gateway-os-full

Provides a full LoRa Server and LoRa App Server environment running on the gateway, on top of all the features that are provided by the lora-gateway-os-base image.
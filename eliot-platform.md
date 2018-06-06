# Presentation

## eliot

eliot, for ExperimentaL Internet Of Things, is a platform developed by [fieldcloud SAS](fieldcloud.com) to test and validate IoT network connectivity.

## Purpose

The objective of eliot platform is to help developers connect heterogeneous devices to various networks and collect data into specific applications. 

Sensor data are accessible via a *unified* JSON format no matter the network they're connected to.

eliot store received data and allow developers access for development usages. For production, the good practice is to use external services where data are transmitted.

# Principles

## eliot architecture

eliot cloud platform accepts data from devices connected to:

* sigfox
* Objenious (LoRa)
* inmarsat (LoRa)
* gsm/GPRS, 3G, 4G 
* wifi
* on demand

![](https://github.com/fieldcloud/eliot-api/blob/master/eliot%20platform.png)

## Typical use case

eliot platform simplify objects deployement when:

* the same object is deployed in different locations and accessible networks are differents
* for the same site, objects require different capabilities and connectivity

![](https://github.com/fieldcloud/eliot-api/blob/master/eliot%20data%20transfer.png)

## eliot json objects

Data are stored and transmitted respecting json format:

```json
{
    "client": "", 
    "eliot_time": "2018-06-05 16:14:35.367015",
    "id": "",
    "response_data": {
        "code": null,
        "payload": "",
        "trainer_kit": ""
    },
    "response_meta": {
        "com_type": "",
        "data_type": "uplink",
        "error": null,
        "id_module": "",
        "latitude": "",
        "longitude": "",
        "rssi": "",
        "station": "",
        "time": "2018-06-05 16:14:34"
    },
    "time": "2018-06-05 16:14:35.363014"
}
```

json object description:

* client: client id
* eliot_time: when data are stored
* id: device serial number
* time: when eliot receive the message
* response_data: data from sensor

    * payload: data hexadecimal representation
    * trainer_kit: device group id

* response_meta: additionnal information from network operator

    * com_type: network operator and 
    * data_type: type of message (uplink)
    * error: error message and type
    * id_module: operator UID
    * latitude: estimated device latitude from operator
    * longitude: estimated device longitude from operator
    * rssi: signal quality
    * station: operator basestation id
    * time: operator time


# API

## Sensor side

To allow sensor send data throw heterogeneous networks, fieldcloud has developed and configure specific connectors. Those connectors are setup by fieldcloud's team for each network operator.

## Data access side

To allow developpers access data received by eliot platform, fieldcloud has developed a RESTful API. For more informations about this API, please visit [online specification](https://doc.eliot.in/api/#).

# Provisioning

## Client creation

Ask your fieldcloud contact for client creation and api key provisioning.

## Sensor provisioning

For sensor provisioning, fill the [exchange sheet.](https://github.com/fieldcloud/eliot-api/raw/master/Device%20serial%20numbers.xlsx)
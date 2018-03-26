## JSON Serialization
---
The following section defines examples of the service description which can be taken as template.

### Data aggregator
---
This *SCF* pattern present the service which monitors the device properties to produce aggregated values to the Service user. This example describes the resource monitoring service which reads the Actual energy and water consumption and produces the average values. Note, properties does not have read_links nor pid provided -  this means that these properties are not available in VICINITY Peer to peer network, however it is only available through the service interface.

```javascript
{
  "name": "Resource monitoring service",
  "type": "Service",
  "version": "1.0.1",
  "oid": "f9bcceae-16f3-11e8-b642-0ed5f89f718b",
  "requirements":{
    "properties": [
      {
        "monitors":"ActualEnergyConsumption",
        "output": {
          "datatype" : "",
          "units" :"kwh"
        },
        "required": ['averagePowerConsumption']
      },
      {
        "monitors":"ActualWaterConsumption",
        "output": {
          "datatype": "",
          "units": "m3h"
        },
        "required": ['averageWaterConsumption']
      }]
  }
  "properties": [
    {
        "monitors" : "AveragePowerConsumption",
        "pid": "averagePowerConsumption",
        "requirement": "true",
        "output" : {
            "datatype" : "float",
            "units" : "kW"
        }
      }
    {
        "monitors" : "AverageWaterConsumption",
        "pid": "averageWaterConsumption",
        "output" : {
            "datatype" : "float",
            "units" : "m3"
        }
    }
  ]
}
```

#### Supporting multiple interaction patterns of one interaction resource
There might be the case that service supports the two interaction patterns to monitor on interaction resource, e.g. actual energy consumption. In this case the fragment of the *SCF* will looks like as follows.
```javascript
"requirements":{
  "properties": [
    {
      "monitors":"ActualEnergyConsumption",
      "output": {
        "datatype" : "",
        "units" :"kwh"
      }
    }],
  "events": [
    {
      "monitors":"ActualEnergyConsuption",
      "output": {
        "datatype" : "",
        "units" :"kwh"
      }
    }
  ]
}
```

### Ecosystem controller
---
Ecosystem controller is able to monitor the devices for particular properties and perform the control actions based on business logic. Note, that *SCF* does not describes the business logic. However, it defines the required action available which needs will be used by the service to perform control actions.

```javascript
{
  "name": "Resource management service",
  "type": "Service",
  "version": "1.0.1",
  "oid": "f9bcceae-16f3-11e8-b642-0ed5f89f718b",
  "requirements":{
    "properties": [
      {
        "monitors":"ActualEnergyConsumption",
        "output": {
          "datatype" : "",
          "units" :"kwh"
        },
        "required": ['averagePowerConsumption']
      },
      {
        "monitors":"ActualWaterConsumption",
        "output": {
          "datatype": "",
          "units": "m3h"
        }
        "required": ['averageWaterConsumption']
      }],
    "actions": [
      {
        "affects": "OnOff",
        "input" : {
          "datatype": "",
          "units": "Adimensional"
        }
        "required": ['waterLeak']
      }
    ],
    "events": [
      {
        "monitors":"WaterLeak",
        "output": {
          "datatype": "boolean",
          "units": "Adimensional"
        }
        "required": ['waterLeak']
      }
    ]
  }
  "properties": [
    {
      "monitors" : "AveragePowerConsumption",
      "pid": "averagePowerConsumption",
      "output" : {
          "datatype" : "float",
          "units" : "kW"
      }
      "read_links": [
        {
          "href" : "http://api.myexample.com/avgPowerConsumption",
          "mediaType" : "application/json"
        }
      ]
    },
    {
      "monitors" : "AverageWaterConsumption",
      "pid": "averageWaterConsumption",
      "output" : {
          "datatype" : "float",
          "units" : "m3"
      }
    },
    {
      "monitors" : "WaterLeak",
      "pid": "waterLeak",
      "output" : {
          "datatype" : "boolean",
          "units" : "Adimensional"
      }
    }
  ]
}
```
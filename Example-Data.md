A collection of example datasets for development purposes. 

# Canadian ICE, 2019 Kia Sorento SXL




```
vehicle_data:
  vehicleStatus:
    lastStatusDate: '20211111203748'
    airCtrlOn: false
    engine: false
    doorLock: false
    doorOpen:
      frontLeft: 0
      frontRight: 0
      backLeft: 0
      backRight: 0
    trunkOpen: false
    airTempUnit: C
    airTemp:
      value: 01H
      unit: 0
    defrost: false
    lowFuelLight: false
    acc: false
    hoodOpen: false
    transCond: true
    dte: {}
    tirePressureLamp: {}
    battery:
      batSoc: 52
      batSignalReferenceValue: {}
    remoteIgnition: true
    seatHeaterVentInfo: {}
    sleepModeCheck: false
    lampWireStatus:
      headLamp: {}
      stopLamp: {}
      turnSignalLamp: {}
    windowOpen: {}
    engineRuntime: {}
    time: '20211111203748'
  odometer:
    unit: 1
    value: 39241.5
  nextService:
    unit: 1
    value: 50769
  lastService:
    unit: 1
    value: 38769
  vehicleLocation:
    head: 280
    coord:
      lat: XX.867483
      lon: -XXX.032106
      alt: 1041
      type: 0
    accuracy:
      hdop: 6
      pdop: 11
    time: '20211111202116'
    speed:
      value: 0
      unit: 0
vehicle_name: SORENTO (UMA) SXL (BROWN NAPPA
friendly_name: Sorento Data
```

# EU EV 2019 NIRO

```JSON
{
   "vehicle_data": {
      "vehicleLocation": {
         "coord": {
            "lat": ,
            "lon": ,
            "alt": 7,
            "type": 0
         },
         "head": 167,
         "speed": {
            "value": 0,
            "unit": 1
         },
         "accuracy": {
            "hdop": 10,
            "pdop": 10
         },
         "time": "20210411084930"
      },
      "vehicleStatus": {
         "airCtrlOn": false,
         "engine": false,
         "doorLock": true,
         "doorOpen": {
            "frontLeft": 0,
            "frontRight": 0,
            "backLeft": 0,
            "backRight": 0
         },
         "trunkOpen": false,
         "airTemp": {
            "value": "14H",
            "unit": 0,
            "hvacTempType": 1
         },
         "defrost": false,
         "acc": false,
         "evStatus": {
            "batteryCharge": false,
            "batteryStatus": 69,
            "batteryPlugin": 0,
            "remainTime2": {
               "etc1": {
                  "value": 20,
                  "unit": 1
               },
               "etc2": {
                  "value": 235,
                  "unit": 1
               },
               "etc3": {
                  "value": 55,
                  "unit": 1
               },
               "atc": {
                  "value": 85,
                  "unit": 1
               }
            },
            "drvDistance": [
               {
                  "rangeByFuel": {
                     "evModeRange": {
                        "value": 270,
                        "unit": 1
                     },
                     "totalAvailableRange": {
                        "value": 270,
                        "unit": 1
                     }
                  },
                  "type": 2
               }
            ],
            "reservChargeInfos": {
               "reservChargeInfo": {
                  "reservChargeInfoDetail": {
                     "reservInfo": {
                        "day": [
                           4
                        ],
                        "time": {
                           "time": "0530",
                           "timeSection": 0
                        }
                     },
                     "reservChargeSet": false,
                     "reservFatcSet": {
                        "defrost": false,
                        "airTemp": {
                           "value": "0CH",
                           "unit": 0
                        },
                        "airCtrl": 0,
                        "heating1": 0
                     }
                  }
               },
               "offpeakPowerInfo": {
                  "offPeakPowerTime1": {
                     "starttime": {
                        "time": "1200",
                        "timeSection": 0
                     },
                     "endtime": {
                        "time": "1200",
                        "timeSection": 0
                     }
                  },
                  "offPeakPowerFlag": 0
               },
               "reserveChargeInfo2": {
                  "reservChargeInfoDetail": {
                     "reservInfo": {
                        "day": [
                           4
                        ],
                        "time": {
                           "time": "1200",
                           "timeSection": 0
                        }
                     },
                     "reservChargeSet": false,
                     "reservFatcSet": {
                        "defrost": false,
                        "airTemp": {
                           "value": "0CH",
                           "unit": 0
                        },
                        "airCtrl": 0,
                        "heating1": 0
                     }
                  }
               },
               "reservFlag": 0,
               "ect": {
                  "start": {
                     "day": 9,
                     "time": {
                        "time": "1200",
                        "timeSection": 0
                     }
                  },
                  "end": {
                     "day": 9,
                     "time": {
                        "time": "1200",
                        "timeSection": 0
                     }
                  }
               },
               "targetSOClist": [
                  {
                     "targetSOClevel": 80,
                     "dte": {
                        "rangeByFuel": {
                           "evModeRange": {
                              "value": 314,
                              "unit": 1
                           },
                           "totalAvailableRange": {
                              "value": 314,
                              "unit": 1
                           }
                        },
                        "type": 2
                     },
                     "plugType": 0
                  },
                  {
                     "targetSOClevel": 80,
                     "dte": {
                        "rangeByFuel": {
                           "evModeRange": {
                              "value": 314,
                              "unit": 1
                           },
                           "totalAvailableRange": {
                              "value": 314,
                              "unit": 1
                           }
                        },
                        "type": 2
                     },
                     "plugType": 1
                  }
               ]
            }
         },
         "ign3": true,
         "hoodOpen": false,
         "transCond": true,
         "steerWheelHeat": 0,
         "sideBackWindowHeat": 0,
         "tirePressureLamp": {
            "tirePressureLampAll": 0,
            "tirePressureLampFL": 0,
            "tirePressureLampFR": 0,
            "tirePressureLampRL": 0,
            "tirePressureLampRR": 0
         },
         "battery": {
            "batSoc": 62,
            "batState": 0
         },
         "time": "20210411084931"
      },
      "odometer": {
         "value": 1764,
         "unit": 1
      }
   },
   "friendly_name": "NIRO EV 19 Data"
}
```
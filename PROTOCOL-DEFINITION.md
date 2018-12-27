**PROTOCOL VERSION 1.0**

Every device should have its own unique device ID, which we call **hw_id**. Every backend implementation should have own unique **be_id** defined, which (together with IP address, port and credentials) will be used for device registration process.

### HW_ID algorithm

**hw_id** of device should be unique and unchangeable across all devices in the world. It's proposed to use Serial number of CPU to use as **hw_id**.

Serial number can be found insider `/proc/cpuinfo` file.

# MQTT TOPICS
We use MQTT transport for communication between system components.

* **init_<be_id>** – device should talk to this topic during registration period
* **dev_<hw_id>** – backend sends messages to this topic to reach device
* **be_<hw_id>** – device sends messages to this topic to reach backend

# MESSAGE DEFINITION 

Messages are encoded in JSON-string format and sent over MQTT topics. Generic message definition is the following:

```javascript
{
  "mid": <message id>,
  "data": <payload specific for mid>
}
```

Following messages are defined in the protocol:

## REGISTER

This message should be sent to topic **init_<be_id>** and used for device registration in the system. Device should resend this message every 60 seconds by default. Server may change this value by setting `registration_delay` field in `REGISTER_RESP`. By resending `REGISTER` we add monitoring functionality into backend, allowing us to understand if device went offline or back to online.

```javascript
{
  "version": <Version of supported protocol>,
  "hw_id": <Unique hw_id of device>,
  "name": <Default device name in free form>,
  "sensors": [Array of sensor objects supported by device],
  "actions": [Optional array of device actions]
}
```

Every sensor object is encoded in the following format:

```javascript
{
  "id": <Unique id of sensor>,
  "type": <Sensor type>,
  "actions": [Optional array of sensor specific actions]
}
```

Every action object is encoded in the following format:

```javascript
{
  "id": <Unique id of action>,
  "name": <Human readable name of action>
}
```

After device registration procedure is performed, communication should be switched from **init_<be_id>** topic to device specific topics.

## REGISTER_RESP

Message is sent by backends as a confirmation about registration procedure. It will be sent to topic `dev_<hw_id>`.

```javascript
{
  "status": ["OK" | <String: reason of failure>],
  "registration_delay": <Optional time in seconds when to send next REGISTER>
}
```

## SENSOR_DATA

Notify backend that sensor data is changed.

```javascript
{
  "sensor_id": <Unique identity of sensor>,
  "value": <Value on sensor>,
  "ts": <Optional, current unix time in seconds when value was read by device>
}
```

## REQ_DEVICE_ACTION

This message is used to request device specific action to be performed.

```javascript
{
  "id": <Device action id>
}
```

## REQ_SENSOR_ACTION

This message is used to request sensor specific action to be performed.

```javascript
{
  "id": <Sensor action id>,
  "sensor_id": <ID of sensor>
}
```

## RESP_DEVICE_ACTION

This message is used to notify backend that action was executed.

```javascript
{
  "id": <Device action id>,
  "status": <Action status>,
  "data": <Optional data object related to action result>
}
```

## RESP_SENSOR_ACTION

This message is used to notify backend that action was executed.

```javascript
{
  "id": <Device or sensor action id>,
  "sensor_id": <Sensor id>,
  "status": <Action status>,
  "data": <Optional data object related to action result>
}
```

# SENSORS

Sensor is something that can either present some useful value or perform some action. Every device should assign unique sensor id for every supported sensor. It's up to the device manufacturer to support and allocate sensor ids.

## SENSOR TYPES

Following sensor types are reserved by the protocol:

| **SENSOR TYPE** | **NAME** |
|-------------|-----|
| led.one_color | 1 colour LED |
| sensor.temperature | Temperature |
| sensor.humidity | Humidity |

## ACTION ID

There are two types of actions: COMMON and CUSTOM.

CUSTOM actions are defined by device manufacturer and encoded as `custom.<id defined by manufacturer>`.

COMMON actions are defined inside this protocol specification.

| **COMMON ACTION** | **NAME** |
|-------------|-----|
| common.read | Read value of sensor |

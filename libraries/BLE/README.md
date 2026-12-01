# BLE library for PSOC 6

This library provides Bluetooth Low Energy central and peripheral features
for the `CY8CPROTO-063-BLE`. Its API matches subset of ArduinoBLE-style. But it is **not a drop-in replacement** for
[official ArduinoBLE](https://docs.arduino.cc/libraries/arduinoble/).

## Supported API

| Class | Supported methods and features |
| --- | --- |
| `BLE` | `begin()`, `end()`, `poll()`, `addService()`, `advertise(localName, serviceUuid)`, `stopAdvertise()`, `scan(serviceUuid)`, `stopScan()`, `available()`, `central()`, `connected()`, `lastError()` |
| `BLEDevice` | `address()`, `hasAddress()`, `localName()`, `hasLocalName()`, `rssi()`, `advertisedServiceUuidCount()`, `advertisedServiceUuid(index)`, `hasAdvertisedServiceUuid(uuid)`, `connect()`, `disconnect()`, `connected()`, `discoverAttributes()`, `serviceCount()`, `service(index/uuid)` |
| `BLEService` | Construct with a UUID; `addCharacteristic()`, `characteristicCount()`, `characteristic(index/uuid)` |
| `BLECharacteristic` | Construct with a UUID, properties, and optional value size; `uuid()`, `properties()`, `valueSize()`, `valueLength()`, `value()`, `readValue(buffer, length)`, `writeValue(bytes, length)` or `writeValue(string)`, `written()`, `subscribed()`, `subscribe()`, `unsubscribe()`, `valueUpdated()`, `isRemote()` |
| `BLEDescriptor` | Construct a UUID/value object and read its UUID, value, and length. Descriptors cannot be attached to a characteristic. |

Call `BLE.poll()` regularly from `loop()` so queued events are processed.
Check the `bool` result of operations that can fail; use `BLE.lastError()` for
the latest error. This implementation supports one active connection, up to
four services, and up to eight characteristics per service.

## Not supported from official ArduinoBLE

The following common official ArduinoBLE APIs are not provided by this
library:

* **Scanning options:** `scan(withDuplicates)`, `scanForName()`, and
  `scanForAddress()`. There is no `scanForUuid()` method; instead,
  `scan(serviceUuid)` takes an optional UUID string filter. It does not take
  a duplicate-filter flag.
* **Advertising configuration:** `setLocalName()`,
  `setAdvertisedServiceUuid()`, `setAdvertisedService()`,
  `setManufacturerData()`, `setDeviceName()`, `setAppearance()`,
  `setAdvertisingInterval()`, `setConnectionInterval()`, `setConnectable()`,
  `setAdvertisingData()`, and `setScanResponseData()`. Supply the local name
  and optional service UUID directly to `advertise(localName, serviceUuid)`.
* **Callbacks and local-device helpers:** `BLE.setEventHandler()`,
  `BLE.poll(timeout)`, `BLE.address()`, `BLE.rssi()`, and
  `BLE.disconnect()`. `BLEDevice::poll()` is also unavailable. Use
  `BLE.poll()` and inspect characteristic state with `written()`,
  `valueUpdated()`, or `subscribed()`.
* **Additional device discovery and data:** `BLEDevice::discoverService()`,
  `hasService()`, `hasCharacteristic()`, device-level characteristic
  lookup, advertisement/manufacturer data access, `deviceName()`,
  `appearance()`, and the `BLEDevice` boolean conversion. This library
  discovers all attributes with `discoverAttributes()` and provides
  service/characteristic lookup on the discovered services. `BLEService`
  also lacks `clear()`, `hasCharacteristic()`, and boolean conversion.
* **Extended characteristic and descriptor APIs:** typed `readValue()` and
  `writeValue()` overloads, `writeValue(..., withResponse)`, `setValue()`,
  `operator[]`, `broadcast()`, `addDescriptor()`, descriptor lookup,
  characteristic event handlers, and `canRead()`/`read()`/`canWrite()`/
  `canSubscribe()`/`canUnsubscribe()`.

The method names, arguments, return types, and behavior listed above are
specific to this core. Check the [examples](./examples/) for usage patterns
and the [official ArduinoBLE API documentation](https://docs.arduino.cc/libraries/arduinoble/)
when porting a sketch.

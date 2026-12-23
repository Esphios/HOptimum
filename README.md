# HOptimum

An integrated hotel-management prototype: a mobile app, RFID door locks and license plate recognition for the garage, all connected to one backend.

Built by a team of four as a Computer Engineering capstone project in 2022. This repository links the project's four parts as Git submodules.

## How it fits together

```mermaid
flowchart LR
    App[Flutter app<br/>guests and staff] --> API[HOptimum API<br/>Node.js + Express]
    Lock[RFID door lock<br/>Wi-Fi microcontroller] -->|card and lock ID| API
    Garage[Garage camera<br/>Raspberry Pi 4] -->|plate and direction| API
    API --> DB[(MongoDB)]
```

- **Door lock:** reads an RFID card and asks the API whether to open the room. A relay releases the lock, and an LED shows whether access was granted.
- **Garage:** motion sensors detect a car, then OpenCV and Tesseract read its plate. The software opens the gate and reports entries and exits to the API.
- **App:** covers reservations, services, expenses and notifications for guests, plus cleaning and security screens for staff.
- **API:** stores guests, staff, rooms, reservations, cars and access logs, and notifies connected clients in real time over WebSocket.

## Components

| Component | Technology | Author |
| --- | --- | --- |
| [HOptimumAPI](https://github.com/Esphios/HOptimumAPI) | Node.js, Express, MongoDB, WebSocket | [@Esphios](https://github.com/Esphios) |
| [hoptimum-app](https://github.com/gahammes/hoptimum-app) | Flutter, Dart | [@gahammes](https://github.com/gahammes) |
| [Hoptimum-fechadura](https://github.com/gnf4rinazzo/Hoptimum-fechadura) | Arduino C++, MFRC522 RFID reader | [@gnf4rinazzo](https://github.com/gnf4rinazzo) |
| [tcc_plate-recognition](https://github.com/Discord-g/tcc_plate-recognition) | Python, OpenCV, Tesseract, Raspberry Pi 4 | [@Discord-g](https://github.com/Discord-g) |

## Getting the code

```bash
git clone --recurse-submodules https://github.com/Esphios/HOptimum.git
```

Each component is set up separately. Start with the [API instructions](https://github.com/Esphios/HOptimumAPI#running-locally).

## Status

This is an academic prototype and is not maintained as a product. The submodules point to the 2022 versions. The API has since been updated in its own repository, including stricter device authentication, so the original device code would need changes to work with it.

## License

This repository is distributed under the MIT License. See [`LICENSE`](LICENSE). Each component has its own terms.

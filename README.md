# GPX Route Processing over Sockets (Java)

An early, unfinished prototype of a client / master application that exchanges GPX route files
over TCP sockets. Written in 2023.

## What the code does
- `src/Master.java` – a server on port 8000. For each client connection it reads the incoming
  GPX data, extracts every `<wpt>` element (latitude, longitude, elevation, time) into `Waypoint`
  objects and prints them.
- `src/Application.java` – a client that connects to `localhost:8000` and sends the six files
  `route1.gpx` … `route6.gpx` from the working directory.
- `src/Waypoint.java` – the waypoint data class.
- `src/Worker.java` – an empty class; worker processing is not implemented.

`gpx/` holds the same six routes as the repository root, and `segments/` two GPX segments.

## Technologies
Java (standard library only: `java.net` sockets, `java.nio.file`). Eclipse project files are included.

## Running
Requires a JDK. From the repository root:
```bash
javac -d bin src/*.java
java -cp bin Master        # terminal 1
java -cp bin Application   # terminal 2, from the repository root so the route files are found
```

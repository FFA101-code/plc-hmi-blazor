# PLC HMI in Blazor (.NET 10)

A Blazor Server (.NET 10) demo of a PLC operator screen (HMI). The main page simulates a mixer
station and shows it the way an operator panel would: live gauges, machine controls, interlocks,
digital I/O and an alarm list. There is no real PLC behind it; the process is simulated in the
page, so it runs anywhere.

The repo also shows a simple container pipeline: a multi-stage Dockerfile and a GitHub Actions
workflow that builds the image and pushes it to Docker Hub.

## The PLC HMI page (`/plc-hmi`)

- **Process values:** dials for motor speed, temperature and pressure, plus bars such as tank level, colour-coded by warning and trip zones.
- **Machine control:** Manual and Auto modes, speed setpoint, and Start, Stop, Emergency Stop and Reset buttons that are only enabled when the machine state allows them.
- **State machine:** Stopped, Starting, Running, Stopping and Fault, with ramp-up and ramp-down.
- **Interlocks:** for example, the guard door must be closed before a reset is accepted.
- **Alarms and events:** warnings and trips for temperature, tank level and vibration, with codes, timestamps, acknowledge and clear.
- **Field simulation:** switches for the guard door, refill pump and cooling fan, and a button that injects a heat disturbance, so you can provoke alarms and trips.

The screen updates every 250 ms using Blazor's interactive server rendering.

Other pages: `/toggle` (a start/stop timer example) and the default template pages (`/counter`, `/weather`).

## Run locally

Prerequisite: .NET 10 SDK.

    dotnet run

Then open http://localhost:5210/plc-hmi

## Run with Docker

    docker build -t blazorapp1 .
    docker run -p 8080:8080 blazorapp1

Then open http://localhost:8080/plc-hmi

## CI/CD

`.github/workflows/ci.yml` runs on every push to `main`. It builds the Docker image (the build
compiles the app, so a compile error fails the pipeline) and pushes it to Docker Hub as
`blazorapp1:latest` and `blazorapp1:<commit sha>`.

To use it in your own fork, add two repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

## Project structure

| Path | Contents |
| --- | --- |
| `Components/Pages/PLC_HMI.razor` | The operator screen and its simulation |
| `Components/Pages/PLC_HMI.razor.css` | Styling for the screen |
| `Components/Pages/Toggle.razor` | Start/stop timer example |
| `Components/Layout/` | Layout and navigation menu |
| `Dockerfile` | Multi-stage build: SDK image to publish, ASP.NET runtime image to run |
| `.github/workflows/ci.yml` | Build and push to Docker Hub |

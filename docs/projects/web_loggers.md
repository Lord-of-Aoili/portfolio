# Power Line Fault & Mid-Span Loggers

Two small web apps that replaced paper logging in the aircraft during powerline inspections. Observers used to write faults down on paper and someone typed them up afterwards. Now each fault is logged straight to a CSV as it's spotted, so the data is cleaner and more useful by the time it's back on the ground.

The server runs on a laptop in the aircraft, and any device on the same network can log to it through the browser.

**Source code:** [github.com/Lord-of-Aoili/powerline-fault-logger](https://github.com/Lord-of-Aoili/powerline-fault-logger)

## Demo

[![Fault logger demo video](https://img.youtube.com/vi/_0lU9sIuLnQ/hqdefault.jpg)](https://www.youtube.com/watch?v=_0lU9sIuLnQ)

*Click to watch the fault logger in use on YouTube.*

## Fault Logger
- Fault buttons grouped by asset type (poles, crossarms, conductors and so on), with pop-ups for the specific fault
- Observer and depot set once per session and stamped on every record
- One CSV per flight, named by date and flight number, with a "New Flight" button
- Records include location, WASP ID, label, image references, depot, vicinity, bush fire area, date, observer and notes
- Download the CSV or shut the server down from the UI

## Mid-Span Logger
A lighter version for the spans between structures. Set the line once, then tap where on the span the issue is (left, middle, right, top, bottom). Each tap is logged with the line, face and a timestamp to one CSV per line.

![Mid-span logger](https://raw.githubusercontent.com/Lord-of-Aoili/portfolio/main/docs/assets/midspan_logger.png)

## Running it
```sh
git clone https://github.com/Lord-of-Aoili/powerline-fault-logger
cd powerline-fault-logger/app        # or mid-span-logger/app
npm install
node app.js
```
Then open `http://localhost:3000`, or `http://<laptop-ip>:3000` from another device on the network.

## Built with
Node.js, Express, and plain HTML, CSS and JavaScript.

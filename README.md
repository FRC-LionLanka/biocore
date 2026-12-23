# 2027 Biocore
Your one stop shop for Lion Lanka 12560's FRC Biocore code!
<br>

## Getting Started
1. Clone the repo onto your local machine and open it in VS Code (install the recommended extensions too!):
```sh
git clone https://github.com/frc-lionlanka/biocore
cd biocore
```

2. Install neccesary dependencies:
```sh
uv sync
uv run robotpy sync --no-install
```

3. Setup automatic formatting/linting, this will make code stay nice and uniform with minimal effort!
```sh
uv run prek install
```
<br>

You're all done now, get ready to control robots!

## Testing & Deploying Code
### Simulation
Run your code in simulation, remotely test without robot access.
```sh
uv run robotpy sim
```

### Deploy
Connect to the robot's WiFi and then deploy your code.
```sh
uv run robotpy deploy
```

## Resources
Example code for many mechanisms/subsystems can be found on the [mostrobotpy repository](https://github.com/robotpy/mostrobotpy/tree/main/examples/robot). Bear in mind, code structure may be different to what's used here.
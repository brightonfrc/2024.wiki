# 🔌 Running Code on the Robot
> 🍏 If you're using MacOS rather than Windows, unfortunately you can't do this.

1. If you want to run a tested version that can be used in matches, please ensure you are on the `main` branch in GitHub Desktop. Otherwise, ensure you are on the feature-specific branch you are testing.
2. Open the Command Palette using the keyboard shortcut `Ctrl`+`Shift`+`P`, then enter "Build Robot Code". Fix any bugs if it fails, and let it download any dependencies while online.
3. Ensure all of the hardware is wired correctly using the [wiring diagram](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/intro-to-frc-robot-wiring.html). Turn the robot on by closing the circuit at the circuit breaker, and wait for it to initialise.

> [🚨 For safety rules and hardware-specific notes please see this page.](https://github.com/BrightonFRC/2024/wiki/Wiring-And-Running-Robot)

|Change Branch on GitHub Desktop|Wiring Diagram|
|-|-|
|![image](https://github.com/brightonfrc/2024/assets/69071853/88ca80ca-8a38-4037-b880-8f4ccf2becd7)|![Wiring Diagram](https://github.com/brightonfrc/2024/assets/69071853/734fdf86-9eb3-4012-b0c4-ee87baa4412f)|

4. Connect the RoboRIO on the robot by USB, or connect to the robot's WiFi network (currently `8173-UntitledSpaceCraft`) on your computer.
5. Open the Command Palette using the keyboard shortcut `Ctrl`+`Shift`+`P`, then enter "Deploy Robot Code".
6. Open the FRC Driver Station App, ensure the Team Number under the gear icon is `8173`, and wait for it to connect to the robot. Plug in the joystick to your computer via USB if needed. [You can find more information about the Driver Station's functionality here.](https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station.html)

|Icon|Driver Station|Ensure Team Number Correct|
|-|-|-|
|![image](https://github.com/brightonfrc/2024/assets/69071853/2efebac1-38f3-4c9b-8baa-4071168ec1c0)|![image](https://github.com/brightonfrc/2024/assets/69071853/def983ae-3b85-4d1f-99b0-e8cd962576d1)|![image](https://github.com/brightonfrc/2024/assets/69071853/b6c9ba91-7089-488d-bcea-d53fc9397406)|

7. Select the Op Mode you want to run (TeleOperated / Autonomous / etc.) then click "Enable" to start the robot.
8. ⚠️ If something goes wrong, ***press the spacebar***, or the circuit breaker on the robot, to emergency-stop the robot. You will then have to restart the whole robot using the circuit breaker.
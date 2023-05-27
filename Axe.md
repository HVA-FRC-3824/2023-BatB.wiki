<h1 align="center">Axe.java</h1>

<h2 align="center">Design</h2>
The Axe in the play IS NOT designed to cut wood. The axe itself is made out of wood and is painted. The only functionality it has is to go up and down. This makes the code simple.

We control the axe using a Talon 500 motor which has a built in Talon FX motor controller.

<h2 align="center">Code Breakdown</h2>

The code is located [here](https://github.com/HVA-FRC-3824/2023-BatB/blob/master/2023-Promobot/src/main/java/frc/robot/subsystems/Axe.java).

The code for the Axe is very simple.

First we need to declare our Talon FX motor controller.

```java
import com.ctre.phoenix.motorcontrol.ControlMode;
import com.ctre.phoenix.motorcontrol.can.TalonFX;

...

private TalonFX AXE_CONTROLLER;
```

Then configure the motor controller to it's proper CAN ID (Located in constants, the ID can be viewed using Pheonix Tuner as well).

```java
public Axe()
{
    AXE_CONTROLLER = new TalonFX(Constants.AXE_MOTOR_ID);
}
```

The only function is to move the axe

```java
public void move_axe(double input)
{
    AXE_CONTROLLER.set(ControlMode.PercentOutput,input);
}
```

To break this down:

* Talon FX's are controlled by using ControlModes. In this case, we're moving the axe with the right joystick on the controller. Since the joystick is a percentage we use the `PercentOutput` controlmode.
* The input is the modified axis data from the Joystick.

This is called and use in `Robot.java`

```java
// Found in robotInit()
AxeController = new Axe();

...

// Found in teleopPeriodic()
AxeController.move_axe(Joystick.getRawAxis(5)*Constants.AXE_INPUT_MULTIPLIER);
```

To break this down:

* The right joystick's X axis is number 5.
* The `Constants.AXE_INPUT_MULTIPLIER` is set to 10% in constants. This is so that the Axe motor doesn't break itself since the Axe has a limited range of motion.

<h2 align="center">Design Choices</h2>

* Instead of having an `init()` function in the Axe class we use the constructor as it is called everytime the class in created anyways.
* We use percent output and manual controls instead of a command to drop the Axe to allow it to look more realistic and to let the operator have fine tuned control
* We have an axe input multiplier to not break the axe (I maybe have done this) 
* I made the variables all caps with underscores as I find that is easiest to read at glance and with no case sensitivity it's hard to mispell the variables.
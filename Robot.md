<h1 align="center">Robot.java</h1>

<h2 align="center">Design</h2>

`Robot.java` is the file that houses all the subsystem objects, and is what "runs" whilst the robot is on.

This is where you should initialize everything for the robot, mainly subsystems and other objects.

Robot also should handle `teleopPeriodic()` which is where all your control code and peridiocally called functions reside.

For example, the driving code for WestCoast / Swerve.

> Note, periodic functions call around every 200 ms, or 5 times a second. DO NOT put super performance heavy code in periodic or it will lag the robot!

<h2 align="center">Code Breakdown</h2>

The code is [here](https://github.com/HVA-FRC-3824/2023-BatB/blob/master/2023-Promobot/src/main/java/frc/robot/Robot.java)

We'll start off with our initialization

```java
private Joystick Joystick;
public static WestCoast WestCoastDrive;
public static Pneumatics PneumaticsControl;
public static Axe AxeController;

@Override
public void robotInit() {
    WestCoastDrive = new WestCoast();
    PneumaticsControl = new Pneumatics(Constants.PNEUMATICS_CAN_ID);
    Joystick = new Joystick(Constants.CONTROLLER_ID);
    AxeController = new Axe();
}
```

To break this down:

* We use `@Override` to declare that we have our own init code. Since `Robot.java` extends `TimedRobot` these methods already exist and must be overridden to have our own code. This is standard practice and don't be scared by the fact that we are overriding it.
* Then we create and initialize our Subsystems and Joystick.
* The Joystick is kept private because it should only be seen in this `Robot.java` context.
* The rest are public and static so they can be called on and used elsewhere in the code if needed without having to be re-declared.
* All of the IDs come from `Constants.java` which is essentially a large store for constant variables.

Then we have our periodic function

```java
@Override
public void teleopPeriodic() {
    WestCoastDrive.drive(-Joystick.getY() * Constants.INPUT_MULTIPLIER_FORWARD, -Joystick.getX() * Constants.INPUT_MULTIPLIER_SIDEWAYS);
    AxeController.move_axe(Joystick.getRawAxis(5)*Constants.AXE_INPUT_MULTIPLIER);
    
    // Triggers control the solenoid 
    if(Joystick.getRawAxis(2) == 1)
    {
      PneumaticsControl.void_air();
    }

    if(Joystick.getRawAxis(3) == 1)
    {
      PneumaticsControl.close_solenoid();
    }
}
```

To break this down:

* Things that need to be responsive, such as driving the robot, need to be put in periodic so that they are always ready.
* We have WestCoastDrive taking in inputs from the controller. This is described in better detail in the [WestCoast page](https://github.com/HVA-FRC-3824/2023-BatB/wiki/WestCoast) of this wiki.
* Then we have the controller for the Axe, the Axe is controlled with the right joystick. This is described in better detail in the [Axe page](https://github.com/HVA-FRC-3824/2023-BatB/wiki/Axe) of this wiki.
* Then we have the triggers for opening and closing the solenoid which is used for the destruction act. The left trigger opens the solenoid and the right closes it. This is described in better detail in the [Pneumatics page](https://github.com/HVA-FRC-3824/2023-BatB/wiki/Pneumatics) of this wiki.

<h2 align="center">Design Choices</h2>

* We use `Robot.java` instead of a robot container to hold our object as
    
    1. This is not a very large project
    2. Having two different files to control essentially the same thing is redundant and is not needed
    3. It's perfectly fine and often faster to have the all of the Subsystems declared in the same file they will be used in
* Robot Container's only benefit is that it keeps the file from becoming too long. However, having these two classes takes MORE resources from the robot than just having only robot file
* The idea of using the trigger axis data instead of a button is described already in the Axe wiki page. However, I will reiterate. We used it because the buttons were not working for the controller and we were running out of time. It's a hacky fix and if we had more time it would have been smarter to figure out the buttons.
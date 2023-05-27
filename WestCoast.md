<h1 align="center">WestCoast.java</h1>

WestCoast is driven traditionally with 2-4 motors. We used 2 on each side to power 2 sets of wheels. This drivetrain is also called a differential drive.

> Note. Most of the code for this was taken from the example provide by CTR Electronics

We used 4 Talon SRX motor controllers to drive our motors.

<h2 align="center">Code Breakdown</h2>

The actual `WestCoast.java` file can be found [here](https://github.com/HVA-FRC-3824/2023-BatB/blob/master/2023-Promobot/src/main/java/frc/robot/subsystems/WestCoast.java).

`Constants.java` can be found [here](https://github.com/HVA-FRC-3824/2023-BatB/blob/master/2023-Promobot/src/main/java/frc/robot/Constants.java).

In order to control our motor controllers in code we must declare them like so

```java
    import com.ctre.phoenix.motorcontrol.InvertType;
    import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;  

    ...
    
    // Declare our motor controllers
    WPI_TalonSRX LEFT_MASTER  = new WPI_TalonSRX(Constants.L_MASTER_ID);
    WPI_TalonSRX LEFT_SLAVE   = new WPI_TalonSRX(Constants.L_SLAVE_ID);
    WPI_TalonSRX RIGHT_MASTER = new WPI_TalonSRX(Constants.R_MASTER_ID);
    WPI_TalonSRX RIGHT_SLAVE  = new WPI_TalonSRX(Constants.R_SLAVE_ID);
```

These `Constants.` are declared in our `Constants.java` file. These IDs are just the CAN Ids for each motor controller. This is viewable by using Pheonix Tuner (for CTR related motor controllers, like Falcons and Talons).

We can also create a `DifferientalDrive` class provided by WPILib.

```java
import edu.wpi.first.wpilibj.drive.DifferentialDrive;

...

DifferentialDrive DRIVE_TRAIN;
```

Now it is important that we declare but don't create the `DifferentialDrive` as we first need to setup the motor controllers.

In order to initialize our motor controllers and drive train we need to create initialization code. This is put in our class constructor that is called whenever the class is created.

```java
public WestCoast()
{
    // Configure controllers
    LEFT_MASTER.configFactoryDefault();
    LEFT_SLAVE.configFactoryDefault();
    RIGHT_MASTER.configFactoryDefault();
    RIGHT_SLAVE.configFactoryDefault();

    // Setup pseudo motor group
    LEFT_SLAVE.follow(LEFT_MASTER);
    RIGHT_SLAVE.follow(RIGHT_MASTER);

    // Invert voltages
    LEFT_MASTER.setInverted(Constants.LEFT_INVERTED);
    RIGHT_MASTER.setInverted(Constants.RIGHT_INVERTED);
    LEFT_SLAVE.setInverted(InvertType.FollowMaster);
    RIGHT_SLAVE.setInverted(InvertType.FollowMaster);

    // Init our WPILIB drive thingy
    DRIVE_TRAIN = new DifferentialDrive(LEFT_MASTER,RIGHT_MASTER);
    DRIVE_TRAIN.setSafetyEnabled(Constants.SAFETY_ENABLED);
}
```

Let's break this down

* First we set the default settings for each motor controller. This is usually sufficient for basic usage.
* Then we need to set the slaves to follow the master motors. This is because we are using two motors on each side. We make them follow so they both do the same thing at the same time
* Then we must invert one side. In this case, whether or not they are inverted is based on a pre-defined value set in the `Constants.java` file. This is done so that we can move forward, which is a weird quirk of a WestCoast drivetrain.
```java
    // WestCoast invert type
    public static final boolean RIGHT_INVERTED = true;
    public static final boolean LEFT_INVERTED  = false;
```
* Then we finally construct our drive train, making sure to pass in our master motors. If we were using just one motor for each side we would not write code for the slave motors and just use the masters.
* We disable the safety warnings. These warnings can safely be supressed because we have the motors following each other creating our motor group.

We have only one method for the WestCoast class.

```java
public void drive(double forward, double sideways)
{
    this.DRIVE_TRAIN.arcadeDrive(forward, sideways);
}
```

This takes in inputs from the controller and does the `arcadeDrive` function (which is built into the `DifferentialDrive` class).

This is called peridiocally in `Robot.java` to move the westcoast

```java
WestCoastDrive.drive(-Joystick.getY() * Constants.INPUT_MULTIPLIER_FORWARD -Joystick.getX() * Constants.INPUT_MULTIPLIER_SIDEWAYS);
```

We have an input multiplier so that we can slow down the robot in the constants.

We simply get the X and Y inputs from the controller and multiply them by negative as the controller sends negative values for forward and positive for back. This is controller dependant, and for the Logitech Controllers this is a common fix.

<h2 align="center">Design Choices</h2>

Instead of writing an `init()` function to initiliaze our controllers and drive train, we just put that code in the class constructor as that reduces the amount of methods that need to be called and ran. Since the constructor runs everytime you create the class, it is perfect for initilization.

We don't fully create the drive train until after everything is configured just to make sure that we pass correctly made controllers to the drivetrain.

I made the variables all caps with underscores as I find that is easiest to read at glance and with no case sensitivity it's hard to mispell the variables.
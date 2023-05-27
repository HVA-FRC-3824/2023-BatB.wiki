<h1 align="center">Pneumatics.java</h1>

<h2 align="center">Design</h2>

For the play the robot must "self destruct" or "break" in some compacity. A good effect for this can be created with the use of pressurized air. In order to manipulate and manage this air we use something called Pneumatics, which in simple terms is just hydraulics with air.

In order to "break" we build up a high pressure, 100-120 psi, then suddenly dump the air through a tube that blows powder into the air. Not only does this created that loud air noise but also shoots up what looks like smoke into the air.

We can do this by use of a solenoid. A solenoid is essentially an on/off gate that when turned on lets air flow through.

Through a standard setup of a compressor -> air tank -> solenoid we can store and release air.

In order to generate air for the system we use a compressor. This can be put on a robot, which is generally the case for competition robots that use pistons and need constant air pressure. However, since compressor make really loud noise, we only compress air once and then we are ready for the scene. This means that creating code for the compressor would be useless and could cause issues (such as the compressor compressing mid scene). So instead we just hot wire it.

<h2 align="center">Code Breakdown</h2>

The code is located [here](https://github.com/HVA-FRC-3824/2023-BatB/blob/master/2023-Promobot/src/main/java/frc/robot/subsystems/Pneumatics.java).

First we must create our solenoid in the code. In this case we use a double solenoid with two channels. This is not too important since we close and open both channels at the same time.

```java
import edu.wpi.first.wpilibj.DoubleSolenoid;
import edu.wpi.first.wpilibj.DoubleSolenoid.Value;
import edu.wpi.first.wpilibj.PneumaticsModuleType;

...

private DoubleSolenoid RELEASE_SOLENOID;
```

We then setup the solenoid in the class constructor

```java
public Pneumatics(int can_id)
{
    RELEASE_SOLENOID = new DoubleSolenoid(can_id,PneumaticsModuleType.REVPH, 1, 3);
}
```

Let's break this down

* `can_id` is the id that our Pneumatics Hub has on the canbus. A Pneumatics Hub is a device that interfaces with all your pneumatic devices.
* We then create the solenoid with the `PneumaticsModuleType.REVPH` which stands for REV Robotics Pneumatics Hub which we use.
* The two numbers after that specify the forward and reverse channels. Think of this as the two channels we mentioned earlier. We wired it on the Pneumatics Hub as 1, and 3. In this case only 3 ever is used since that is the only channel that is needed to open. They both need to be supplied anyways.

The class only has 2 methods

```java
// Opens solenoid
public void void_air()
{
    RELEASE_SOLENOID.set(Value.kForward);
    RELEASE_SOLENOID.set(Value.kReverse);
}
```

For this we set both channels, forward (*1*) and reverse (*3*) to be opened.

```java
// Close solenoid
public void close_solenoid()
{
    RELEASE_SOLENOID.set(Value.kOff);
}
```

For this we set the solenoid to off, this is the default position on the solenoid.

These are both called in `Robot.java`

```java
// Located in robotInit()
PneumaticsControl = new Pneumatics(Constants.PNEUMATICS_CAN_ID);

...

// Located in teleopPeridioc()
// Triggers control the solenoid 
if(Joystick.getRawAxis(2) == 1)
{
      PneumaticsControl.void_air();
}

if(Joystick.getRawAxis(3) == 1)
{
  PneumaticsControl.close_solenoid();
}
```

For this we get the trigger values on the controller:

* Left trigger (or axis 2, which can be found in the driver station) opens the solenoid
* Right trigger (or axis 3) closes the solenoid again.

<h2 align="center">Design Choices</h2>

* Instead of having an `init()` function in the Pneumatics class we use the constructor as it is called everytime the class in created anyways.
* All we had was double solenoids, in this case we only needed a single solenoid.
* There was trouble getting the buttons to work on the controller for controlling the solenoid, so I put together a hacky solution to use triggers instead. I don't recommend using triggers for something like this, however I was running out of time and need a control for it. In the future, especially if you have several controls, use the buttons!
* I made the variables all caps with underscores as I find that is easiest to read at glance and with no case sensitivity it's hard to mispell the variables.
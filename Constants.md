<h1 align="center">Constants.java</h1>

<h2 align="center">Design</h2>

The purpose of a seperate constants file is to be able to easily change values throughout the program.

For example, if I have a motor controller at CAN ID 5 and we swap out the motor and it gives an ID of 7 I can just change the value in `Constants.java` and it'll change recursively throughout the program.

<h2 align="center">Code Breakdown</h2>

Link to code is [here](https://github.com/HVA-FRC-3824/2023-BatB/blob/master/2023-Promobot/src/main/java/frc/robot/Constants.java).

Constants follow a very similar pattern for each variable.

```java
public class Constants {
    // Joystick Ids
    public static final int CONTROLLER_ID  = 0;

    // WestCoast Motors
    public static final int L_MASTER_ID = 6;
    public static final int L_SLAVE_ID  = 7;
    public static final int R_MASTER_ID = 1;
    public static final int R_SLAVE_ID  = 4;

    ...
}
```

Let's break this down:

* First we need to make our variable public and static so that it can be referenced throughout the program. This is very important
* Next we declare it as final so that no other pieces of code can change it once it's running
* Then we declare the type and give it a memberable name.
* Make sure to also comment above a variable / group of variables to denote what they are being used for.

<h2 align="center">Design Choices</h2>

* Keeping constants in a seperate file is not *technically* needed but makes the code really easy to modify and keeps it clean.
* I prefer to keep constants or any variables to be all caps with words seperated by underscores, this helps to denote them as variables upon first glance.
* It's usually best not to have objects defined in constants, unless that object needs to be used globably very often and is predefined (I can't imagine many cases of this being used!)
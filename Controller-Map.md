Welcome to the 2023-PowerPlay wiki!

**Unassigned actions**
1. **gamepad1.y** _testing_ Opening claw
1. **gamepad1.a** _testing_ Closing claw
1. Set lift for intake
1. Set lift for driving around
1. Set lift to Low Junction
1. Set lift to Medium Junction
1. Set lift to High Junction

## Gamepad 1
* **gamepad1.left_stick_y** Driving forward and backwards
* **gamepad1.left_stick_x** Strafing left and right
* **gamepad1.right_stick_x** Rotating the robot

## Gamepad 2
* **gamepad2.dpad_down** // Set lift for intake
* gamepad2.left_bumper  // Set lift to ground junction height
* gamepad2.dpad_down // Set lift to on-the-ground height
* gamepad2.dpad_right // Set lift top low height
* gamepad2.dpad_left // Set lift to medium height
            */

// left analog stick horizontal axis

public float left_stick_x = 0f;

// left analog stick vertical axis

public float left_stick_y = 0f;

// right analog stick horizontal axis

public float right_stick_x = 0f;

// right analog stick vertical axis

public float right_stick_y = 0f;

// dpad up

// **Set lift to high goal height**

public boolean dpad_up = false;

// dpad down

// Lift to ground height

public boolean dpad_down = false;

// dpad left

// Lift to medium goal height

public boolean dpad_left = false;

// dpad right

public boolean dpad_right = false;

// button a

public boolean a = false;

// button b

public boolean b = false;

// button x

public boolean x = false;

// button y

public boolean y = false;

// button guide - often the large button in the middle of the controller. The OS may capture this button before it is sent to the app; in which case you'll never receive it.

public boolean guide = false;

// button start

public boolean start = false;

// button back

public boolean back = false;

// button left bumper

** Lift set to junction height, just off the ground **

public boolean left_bumper = false;

// button right bumper

public boolean right_bumper = false;

// left trigger

public float left_trigger = 0f;

// right trigger

public float right_trigger = 0f;
# Test Setup
Before running the test, make sure you have the following charged:
- SteamVR trackers
- Sonar battery
- Power bank to power board
- Roomba robot

Ensure that all of the mentioned components are secured onto the Roomba and turned on. Then, turn on the robot by powering the Coral board using the power bank. Turn on the sonar device's battery as well as connecting the sonar board (located above the power bank) to the 4-port USB hub. **Do not turn on the trackers on the robot yet.** 

Follow the next steps to setting up the test on the laptop and Coral board:

1. On the Alienware laptop, start the SteamVR software from the Steam library. Once SteamVR starts, **turn on the VR trackers on the robot**. You should see the trackers pop up in the devices list. 

2. Navigate to the vr_code folder `cd Projects/vr_code`. Activate the Anaconda environment *tracking* `conda activate tracking`. Run the VR data server `python3 vr_data_server.py`

3. Open another terminal window and activate the Anaconda environment *alfred* `conda activate alfred`. Log into the Coral board `mdt shell`. Once logged in, navigate to the SonoBono directory `cd SonoBono`

# Running the test
We can finally start running our test! There are two types of tests that the robot can run:
- Sonar_Pole.py (default)
- Sonar_Plant.py

Follow the next steps to run test:
1. Select which test to run by editing the *run.sh* file on the Coral board and replacing the script to run on the last line. Save and exit.

2. To run the test, use the command `nohup bash -u ./run.sh > run.log &`

3. This won't output anything except a line about writing stderr to stdout. However, this won't show us what the robot is doing. To see this, run the following command: `tail -f run.log`

Now the robot is running its test! The *Sonar_Pole.py* script can take up to *2-3 hours* to complete, so this may take a while. 

# Errors in the test

## Robot is not moving
If the robot doesn't look like it's moving, take a look at the output of the robot from the `tail -f run.log` command. Look for the following:
- "Rotate to face destination..."
- "Rotate to final angle..."

The following of the three may be happening:
1. If the output says any of the following, then the robot is **still moving**. Just in much smaller movements than we can see. After a few seconds, the robot will move again.

2. However, if the above isn't mentioned you see this instead:
- Please turn on tracker

tthen the trackers turned off due to being idle for too long. Simply walk up to the robot and turn on both of the trackers.

3. If the output says nothing or "Move forward to destination...", then the Roomba's battery must be dead. You must charge the Roomba and restart the test.

## Robot is moving
- **Circle:** If the robot is spinning in an endless circle, then one of the trackers on the robot must be off. Simply walk up to the robot and turn on the tracker that is off.

- **Moving forward:** If the robot is moving forward endlessly, then one of these two things must've happened:
- 1. The test was run using `bash run.sh` and the laptop disconnected from the Coral board during the test. This means the robot was moving forward and when the laptop disconnected, the test terminated and move forward command was the last command sent to the robot. This is called a **hangup**. We must use `nohup` (no hangup) to avoid this problem
- 2. One of the base stations must have moved, making the coordinates of the current VR space the trackers are tracked in different than the last run. You must complete SteamVR's room setup and calibrate the new center.

## Other technical errors
If the robot tries to get sonar data and a byte error occurs, this may mean the sonar device isn't setup correctly. Turn on and off the sonar device's battery as well as unplugging and plugging back in the micro-USB connected to the sonar board above the Coral board's battery pack. 
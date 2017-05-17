Welcome to the carDriveBot wiki!

This Wiki describes the software design for team 1736's "car drive" drivetrain test platform.

The platform is intended as a precursor to a full swerve drive, exploring the concepts of controlling direction by rotating wheel modules.

Only the two front wheels can pivot, and only through a fixed rotation of +/-40 degrees. The driver commands a forward/reverse speed, as well as an angle for steering.

The controls are done on a 2014 cRIO system, so all development is done in netbeans with the 2014 development toolchain.

All motor controllers are Victor 884's. The front two wheel modules are individually controlled by a motor each. Their angle is measured by potentiometer each.

The software is designed to read in the driver steering module angle command, and use the measured angle from the potentiometer to servo the module to the desired angle. 
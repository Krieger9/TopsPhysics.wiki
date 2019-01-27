1. World Gravity can be set in EnvironmentVariables.cs.  Could make usable in inspector as 3 different ints but it doesn't have as much effect on forcing tops towards center so may not be that useful.  Use GravityWell script on "Cork" instead.

2. Cork (SampleScent | BowlArena | Bowl | Cork) has **"Gravity"** setting for it's gravity well level settings how much pull it puts on a PlayerTop

3. Cork **"Torque"** value for it's spin adding component (tops in cork will have their rotation incremented, assuming it is in direction of it's current "reversal" setting).

4. Tops have **"Initial Torque"** setting to determine the initial force applied to their start spin.

5. Tops have **"Engine Torque"** setting to determine if and how much continual force is applied.

6. Tops have **"Reverse Direction"** setting which will reverse the default direction for cooperative spin effecting items.









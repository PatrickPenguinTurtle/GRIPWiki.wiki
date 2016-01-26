To use GRIP as part of an FRC robot project, it may be convenient to automatically run it as a subprocess of your FRCUserProgram. This can be done in a couple lines of language-dependent code.  Then, you can use NetworkTables to retrieve values published from GRIP.

First, make sure you've [deployed the project to the roboRIO](https://github.com/WPIRoboticsProjects/GRIP/wiki/Tutorial:-Deploy-to-the-Robot), then add this code to your robot project.

**Note:** These examples assume you have a Publish Contours step in your pipeline that publishes areas to a subtable called "targets", as shown below.  You can adjust the examples based on what you're actually publishing.

![publish](https://cloud.githubusercontent.com/assets/3964980/12401274/631504f4-bdf3-11e5-85e1-032e47675dae.png)


# Java

```java
import java.io.IOException;
import edu.wpi.first.wpilibj.IterativeRobot;
import edu.wpi.first.wpilibj.networktables.NetworkTable;

public class MyRobot extends IterativeRobot {

	private final static String[] GRIP_ARGS = new String[] {
		"/usr/local/frc/JRE/bin/java", "-jar",
		"/home/lvuser/grip.jar", "/home/lvuser/project.grip" };

	private final NetworkTable grip = NetworkTable.getTable("grip");

	@Override
	public void robotInit() {
		/* Run GRIP in a new process */
		try {
			Runtime.getRuntime().exec(GRIP_ARGS);
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	@Override
	public void autonomousPeriodic() {
		/* Get published values from GRIP using NetworkTables */
		for (double area : grip.getNumberArray("targets/area", new double[0])) {
			System.out.println("Got contour with area=" + area);
		}
	}
}
```

# C++

If your robot program is written in C++, you still must have the JRE (Java Runtime Environment) installed on the roboRIO to run GRIP. If you haven't done this yet, see the [ScreenSteps instructions](http://wpilib.screenstepslive.com/s/4485/m/13809/l/288822-installing-java-8-on-the-roborio-using-the-frc-roborio-java-installer-java-only).

```cpp
#include <unistd.h>
#include <stdio.h>
#include "WPILib.h"

class MyRobot: public IterativeRobot {

	const char *JAVA = "/usr/local/frc/JRE/bin/java";
	char *GRIP_ARGS[5] = { "java", "-jar", "/home/lvuser/grip.jar",
			"/home/lvuser/project.grip", NULL };

public:
	void RobotInit() override {
		/* Run GRIP in a new process */
		if (fork() == 0) {
			if (execv(JAVA, GRIP_ARGS) == -1) {
				perror("Error running GRIP");
			}
		}
	}

	void AutonomousPeriodic() override {
		auto grip = NetworkTable::GetTable("grip");

		/* Get published values from GRIP using NetworkTables */
		auto areas = grip->GetNumberArray("targets/area", llvm::ArrayRef<double>());

		for (auto area : areas) {
			std::cout << "Got contour with area=" << area << std::endl;
		}
	}
};

START_ROBOT_CLASS(MyRobot)
```

## LabVIEW

GRIP communicates through NetworkTables, so it should be possible for it to work with LabVIEW-based robot programs.  If you can get this to work, [let us know](https://gitter.im/WPIRoboticsProjects/GRIP?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) so we can update the documentation!
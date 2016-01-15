To use GRIP as part of an FRC robot project, it may be convenient to automatically run it as a subprocess of your FRCUserProgram. This can be done in a couple lines of language-dependent code.

First, make sure you've [deployed the project to the roboRIO](https://github.com/WPIRoboticsProjects/GRIP/wiki/Tutorial:-Deploy-to-the-Robot), then add this code to your robot project.

# Java

```java
Runtime.getRuntime().exec(new String[]{"/usr/local/frc/JRE/bin/java", "-jar", "grip.jar", filename});
```

---

# C++

If your robot program is written in C++, you still must have the JRE (Java Runtime Environment) installed on the roboRIO to run GRIP. If you haven't done this yet, see the [ScreenSteps instructions](http://wpilib.screenstepslive.com/s/4485/m/13809/l/288822-installing-java-8-on-the-roborio-using-the-frc-roborio-java-installer-java-only).

```cpp
#include "WPILib.h"
#include <unistd.h>

class MyRobot : public SampleRobot {

    const char * const JAVA = "/usr/local/frc/JRE/bin/java";
    const char * const GRIP_JAR = "/home/lvuser/grip.jar";
    const char * const GRIP_PROJECT = "/home/lvuser/myproject.grip";

    std::shared_ptr<NetworkTable> grip = NetworkTable::GetTable("grip");

public:
    MyRobot() {
        if (execl(JAVA, "-jar", GRIP_JAR, GRIP_PROJECT, nullptr) == -1) {
            wpi_setErrnoErrorWithContext("Failed to run GRIP");
        }
    }

    ...
}
```
To get published values from GRIP, you can simply use NetworkTables

```cpp
void MySampleRobotFunction() {
    auto areas = grip->GetNumberArray("myContoursReport/area", llvm::ArrayRef<double>()),
         xs    = grip->GetNumberArray("myContoursReport/x",    llvm::ArrayRef<double>()),
         ys    = grip->GetNumberArray("myContoursReport/y",    llvm::ArrayRef<double>());
        
    for (int i = 0; i < areas.size(); i++) {
        double area = areas[i], x = xs[i], y = ys[i];
        std::cout << "Got contour: area=" << area << ", x=" << x << ", y=" << y << std::endl;
    }
}
```
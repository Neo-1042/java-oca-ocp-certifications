# `while` loop in Java

```java
while(condition) {
    // While the condition is true, this code will be executed
}
```

Let's study a more interesting example. In hardware, `while` loops are everywhere, since they continuously monitor sensors, motors, and temperatures **until a target state is reached**.

Let's give our Blu-Ray player an interesting hardware job: **auto-focusing** the laser lens when a disc is first inserted.

```java
public class OpticalLensFocuser {

    private static final int TARGET_FOCUS_SCORE = 98;
    private static final int MAX_ATTEMPTS = 25;

    public boolean focusLaserOnDisc() {

        int focusScore = readFocusSensor(); // 0 : blurry to 100 : razor sharp
        int lensPositionMicrons = 0; // Physical height of the lens
        int attempts = 0;

        // Keep nudging the lens as long as the image isn't sharp enough
        // AND we are still within the MAX_ATTEMPTS limit
        while (focusScore < TARGET_FOCUS_SCORE && attempts < MAX_ATTEMPTS) {
            lensPositionMicrons += 10; // Move the lens 10 micrometers closer/up
            moveLensActuator(lensPositionMicrons);

            waitMicroseconds(150); // let the physical vibration settle
            focusScore = readFocusSensor();
            attempts++;
        }

        if(focusScore >= TARGET_FOCUS_SCORE) {
            System.out.println("Focus locked at " + lensPositionMicrons + "micrometers");
            return true;
        } else {
            System.out.println("Could not focus: disc may be scratched or warped.");
            return false;
        }
    }

    // Hardware sensor & actuator stubs
    private int readFocusSensor() { return 40; }
    private void moveLensActuator(int microns) { }
    private void waitMicroseconds(int microseconds) { }

}
```

Inside an optical pickup unit, the tiny glass objective lens is not glued in place; it floats on flexible suspension wires and is pushed up and down by **electromagnetic coils** (similar in principle to a tiny speaker).

- **Why focus matters so much**: A Blu-Ray's data layer sits beneath a protective polycarbonate layer, and the microscopic pits are tiny. If the laser spot is even slightly out of focus, the reflected light spreads out and blurs neighboring data tracks together, making the data unreadable.

- **Why wait after moving?** Pushing a microscopic lens with a magnet creates tiny mechanical oscillations. Pausing briefly (`waitMicroseconds`) lets the lens settle so the optical sensor measures a true focus reading rather than motion blur.

## Using Labels with `while` Loops

```java
int i = 0, j = 0;

OUTER_LOOP: while (true) {
    i++;
    j=0;
    INNER_LOOP: while (true) {
        j++;
        System.out.println("i = " + i + ", j = " + j);
        if (j==3) break OUTER_LOOP;
        else if (j==4) continue;
    }
}
```

# `for` and `for each` Loops

```java
for(initialization; condition; update) {
    // Code executed as long as condition is TRUE
}
```

On a Blu-Ray player, a great fit is **sector-by-sector verification** (classic `for` loop with a known sector range) paired with **hardware self-tests** (`for-each` loop over a list of subsystems).

```java
import java.util.List;

// CRC = cyclic redundancy check
// A math checksum that catches bit flips from dust or scratches.
public class BluRayDiagnostics {

    public void verifyDiscSectors(int startSector, int sectorCount) {
        // Classic 'for' loop:
        // Great when you need the exact sector index to command the sled motor
        for (int sector = startSector; sector < startSector + sectorCount ; sector++) {
            seekSledToSector(sector);
            boolean crcOk = readAndVerifySectorCrc(sector);

            if(!crcOk) {
                System.out.println("CRC mismatch at sector " + sector + " - quering retry");
            }
        }
    }

    public void runPowerOnSelftTest(List<String> subsystems) {
        // Enhanced for-each loop
        for (String subsystem : subsystems) {
            boolean healthy = pingHardwareBus(subsystem);
            System.out.println(subsystem + " -> " + (healthy ? "OK" : "FAULT"));
        }
    }

    // Hardware control & bus stubs
    private void seekSledToSector(int sector) {}
    private boolean readAndVerifySectorCrc(int sector) { return true; }
    private boolean pingHardwareBus(String subsystem) { return true; }
}
```

## The Hardware Connection

- **Sled & Sector Addressing**: Optical discs store data in one long spiral track broken into addressable sectors. Stepping through a range in a `for` loop models moving the pickup sled and checking a **CRC** (cyclic redundancy check).

- **Track Pitch & Density**: Blu-Ray's 405 nm blue laser and 0.8 lens aperture resolve a much tighter track pitch (0.30 $\mu$ m) than DVD (0.74 $\mu$ m) or CD (1.6 $\mu$ m), so skipping or misreading even a few sectors is immediately noticeable.

- **Power-On Self-Test(POST)**: Before spinning up a disc, embedded firmware often pings buses/modules (HDMI transmitter, audio DAC, memory controller, tray switch) in sequence - a textbook `for-each` workload.
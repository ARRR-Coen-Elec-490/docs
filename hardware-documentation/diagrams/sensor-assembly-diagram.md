# Sensor Assembly Diagrams

## 1. Description

This file will contain depictions of the sensor assemblies needed for the biomedical wearable device.  Each sensor requires different components and configurations to be integrated into the overall physical enclosure.  In addition, some of the wiring has been included to show the connector compatibility for each sensor assembly.

## 2. Breathing Band Sensors

The breathing band sensor assemblies will be the most intricate to create, requiring the most components out of all the sensor assemblies.  The band must be threaded through a silicone tube to ensure that no perspiration affects the accuracy of the readings.  Each end of the band must be wrapped in stainless steel conductive thread.  To ensure that the thread does not become loose, it must pierce the band perpendicular to its edge.  The top splice markers represent the ends of the thread being crimped to the intermediate wiring (*i.e., WOR105/WIR106*).  The intermediate wiring is then connected to a JST PH 2-pin flying female connector, which will mate with the associated JST PH 2-pin fixed male connector on the primary PCB.  Each end of the band assembly will be sealed with self-adhesive silicone tape, running from the first splice to just past each rube aperture.  This will ensure that no perspiration can enter either side of the breathing band assembly.  Finally, it is important to note that two assemblies are needed for both the thoracic and abdominal readings.  Each assembly will be sewn into the harness using a combination of Velcro and thread anchors, ensuring fixed placement and ample room for stretching simultaneously.

<br>

<div align="center">
    <img src="./assets/breathing-band-assembly.png" alt="Breathing Band Assembly">
</div>

<br>

## 3. PPG Sensor

<br>

<div align="center">
    <img src="./assets/ppg-image.png" alt="PPG Sensor Image">
</div>

<br>

The PPG sensor assembly is used to obtain the heart rate and the blood oxygen saturation readings, requiring the least number of components.  Nevertheless, since optical measurements are incredibly sensitive, the construction of this assembly must be approached with great care.  As such, the PPG sensor must be padded with an EVA foam shell, with the sensor's top (*shown above*) facing the user's sternum.  The shell must be constructed with the following three points in mind:

1. A segment at the bottom of the shell must be cut out to ensure the JST PH 4-pin connection can be made without any interference.
2. The shell must extend past the thickness of the sensor to eliminate external optical interference.
3. The shell must be created in such a way that the sensor can rest on the user's sternum comfortably.

The wiring for this sensor assembly is the most complicated, requiring two separate cable components to create a custom cable assembly.  The PPG sensor has a JST PH 4-pin fixed male connector, thus requiring a flying female counterpart to mate correctly.  On the other hand, as discussed above, a JST PH 5-pin mating is needed.  In this way, the splice marker demonstrates the pin splices described in the [system-level wiring diagram](./system-wiring-diagram.md).

<br>

<div align="center">
    <img src="./assets/ppg-assembly.png" alt="PPG Sensor Assembly">
</div>

<br>

## 4. Body Temperature Sensor

The body temperature assembly requires its own PCB board to be treated as a probe, ultimately requiring fewer components than the breathing bands, but creating its own design challenges.  The PCB would be composed of the sensor and a capacitor to decouple the sensor's ```VDD``` signal.  The appropriate pin connections must be fed to the JST PH 5-pin fixed male connector of the board, mirroring that which has been placed on the primary PCB board.  In this way, a standard double-sided JST PH 5-pin flying female cable assembly can be used to connect both PCB boards.

<br>

<div align="center">
    <img src="./assets/body-temp-assembly.png" alt="Body Temperature Sensor Assembly">
</div>

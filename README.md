📘 8T SRAM Cell Design & SNM Extraction (45nm gpdk45)
📌 Overview

This project presents the design and simulation of a Transmission-Gate Based 8T SRAM Cell using Cadence Virtuoso (gpdk45, 45nm CMOS).

The primary objective was:

Design the 8T SRAM schematic

Perform DC sweep analysis

Generate the Butterfly Curve

Extract Static Noise Margin (SNM)

🧠 8T SRAM Architecture

The designed cell uses:

Cross-coupled inverters for storage

Separate read port (RBL, RWL)

Transmission-gate based write port (WBL, WWL)

Supply voltage: 1.8V (gpdk45 default)

🖼️ Schematic
<img width="1600" height="873" alt="image" src="https://github.com/user-attachments/assets/b42b8032-fb91-4cfc-899a-c8bfad548f68" />


Designed in Cadence Virtuoso Schematic Editor

Technology: gpdk45

Separate read and write paths improve read stability

📊 Butterfly Curve (SNM Extraction)

To evaluate cell stability, a DC sweep was performed and the voltage transfer characteristics (VTC) of the cross-coupled inverters were plotted to generate the butterfly curve.

<img width="1600" height="873" alt="image" src="https://github.com/user-attachments/assets/80d52c7e-2ab8-47e5-86e5-a51b7b79d8c8" />

Method Used:

DC sweep from 0V → VDD

Plot Q vs QB

Mirror one curve

Identify the largest inscribed square

Extract SNM from the side length of that square

📐 Static Noise Margin (SNM)

Static Noise Margin (SNM) is defined as:

The maximum DC noise voltage that can be tolerated by the SRAM cell without flipping its stored state.

SNM is calculated as the side length of the largest square that fits inside the smaller lobe of the butterfly curve.

🛠️ Tools Used

Cadence Virtuoso

Spectre Simulator

gpdk45 Technology

ADE L for DC Analysis

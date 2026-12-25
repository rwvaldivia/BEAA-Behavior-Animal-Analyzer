# BEAA - Behavior Animal Analyzer

**Open-source computer vision tool that monitors laboratory rats on video and flags movement events for the study of epileptic seizures.**

![Video processing window with numbered regions over the cages](Processamento.png)

## Project status

**Work in progress.** The current version detects and records movement. **Seizure detection is not yet implemented** and is planned as future work.

## Overview

BEAA is being developed for the Neurophysiology Department of Escola Paulista de Medicina (EPM), Federal University of São Paulo (UNIFESP).

The laboratory studies stem cell therapy for epilepsy in Sprague Dawley (albino) rats. Epilepsy is induced with pilocarpine, a drug that activates cholinergic pathways, and the frequency of seizures is then observed over time.

The animals are filmed daily in individual cages for two to three months. Each video records 12 animals during an 8-hour observation period, and students watched the footage manually to identify and count the seizures of each animal. BEAA aims to reduce this work and to present the detected events for later review and validation by specialists.

## How it works

1. **Create a project:** choose a video file and mark one region over each cage.
2. **Tune the detection:** adjust the *sensitivity* and *blur* settings and check the result in the preview.
3. **Process:** consecutive frames of each region are compared (frame differencing, thresholding and contour detection) to find movement.
4. **Review:** when movement is sustained, the segment is saved to an AVI file as a numbered event.

> **Note:** at this stage, BEAA detects movement only. It does not detect or diagnose seizures, so the recorded events must be reviewed by a specialist.

## Processing flow

The Java application starts **one thread per region (cage)**, so all cages are analyzed in parallel. Each thread calls the C++ library through JNI, opens the video on its own and analyzes only its region.

```mermaid
flowchart TD
    GUI["Java GUI<br/>video file + one region per cage"] --> POOL["DispatcherThreadPool<br/>started by ThreadObserver"]
    POOL -->|start| T1["Thread: cage 1"]
    POOL -->|start| T2["Thread: cage 2"]
    POOL -->|start| TN["Thread: cage N"]
    T1 -->|JNI| READ
    T2 -->|JNI| READ
    TN -->|JNI| READ

    subgraph NATIVE["C++ / OpenCV: run independently by each thread"]
        READ["Read the next video frame"] --> CROP["Crop the cage region and convert to grayscale"]
        CROP --> DIFF["Difference from the previous frame"]
        DIFF --> FILTER["Threshold, blur and contour detection"]
        FILTER --> CHECK{"Sustained movement<br/>in a 3-second window?"}
        CHECK -->|yes| SAVE["Save the segment to the cage AVI file"]
        CHECK -->|no| DROP["Release older frames"]
        SAVE --> READ
        DROP --> READ
    end

    NATIVE -->|all threads finished| DONE["ThreadObserver reports the processing time"]
```

![BEAA main window](Behavior.png)

## Features

- Multiple projects, with their settings stored in XML
- Numbered regions of interest, one per animal
- Adjustable sensitivity and blur
- Preview and live view of the processing
- Automatic recording of video clips with the detected events

## Future work

- Detection of epileptic seizures, telling them apart from other movements
- Performance: read each video frame only once and share it among the cage threads (currently each thread opens and decodes the video on its own, so 12 cages mean 12 decodings)

## Built with

- **Java 1.7** (Swing) for the graphical interface
- **C++** for the image processing library, connected through JNI
- **OpenCV 2.4.8**

## Repository structure

| Folder | Content |
|---|---|
| `Source - Java` | Graphical interface and processing threads |
| `Source - C` | C++ image processing library and OpenCV studies |
| `Binary` | Windows distribution with runtime, libraries and demo projects |

## Running on Windows

1. Copy the `Binary/ImageProc` folder to `C:\ImageProc` (the application expects this path).
2. Run `ImageProcx86.bat` (the repository includes only the 32-bit OpenCV libraries).
3. Create a new project, or open the demonstration project and update its video file.

## License

GNU General Public License, version 2 or later, as stated in the source file headers.

## Author

Richard William Valdivia

# Technical Skills
InSARLite is a wizard-style application designed to guide users step-by-step through the Small BAseline Subset (SBAS) method for generating surface deformation time series using GMTSAR. While the tool simplifies the workflow through an intuitive graphical user interface (GUI), it is important to note that users should still have a basic understanding of the underlying concepts involved in each SBAS processing step.
The primary goal of InSARLite is to reduce technical barriers for non-expert users, making SBAS implementation more accessible. However, familiarity with the methodology enhances the user’s ability to interpret results and make informed decisions throughout the process.
# System Requirements
The goal is to make InSARLite cross-platform compatible. Testing and adjusting the source code to be compatible with multiple OS, is a time taking process. The code is currently tested on two listed versions of ubuntu. However, the compatibility list will keep updating over time. 
The installation requirements for GMTSAR also apply to InSARLite (https://github.com/gmtsar/gmtsar?utm_source=chatgpt.com). Beyond this minimum configuration, we tested InSARLite on two different systems:  
## High-End
Operating System: Ubuntu 20.04.4 LTS<br/>
Processor: <br/>
* Dual-socket Intel® Xeon® Gold 6248R CPUs @ 3.00 GHz
* 96 logical CPUs (48 physical cores, 2 threads per core)
* CPU max frequency: 4.0 GHz
* L1 Cache: 1.5 MiB, L2 Cache: 48 MiB, L3 Cache: 71.5 MiB
<br/>Memory: 1.5 TiB DDR4 RAM<br/>
Storage: ~200 TiB across multiple drives including high-capacity volumes and SSDs (e.g., 18.2 TiB × 8, 7 TiB × 7)
## Low-End 
Operating System: Ubuntu 24.04.1 LTS<br/>
Processor: <br/>
* 12th Gen Intel® Core™ i7-12700H
* 14 physical cores, 20 logical threads
* Maximum clock speed: 2.3 GHz
<br/>Memory: 32 GiB DDR5 RAM (2 × 16 GiB modules @ 4800 MHz)<br/>
Storage: 2.0 TiB + 1.0 TiB NVMe SSDs<br/>
GPU: Integrated Nvidia T600 & Intel®  IRIS®  Xe Graphics<br/>

### Program language: 
Python 3.8+<br/>
Dependencies:

### Software required: 
GMTSAR

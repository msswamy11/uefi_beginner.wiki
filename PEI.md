## PEIM
Each PEI Module (PEIM) is stored in a file. It consists of the following: <br />

* Standard header
* Execute-in-place code/data section
* Optional relocation information
* Authentication information, if present <br />

The PEIM binary image can be executed in place from its location in the firmware volume (FV) or
from a compressed component that will be shadowed after permanent memory has been installed.
The executable section of the PEIM may be either position-dependent or position-independent code.
If the executable section of the PEIM is position-dependent code, relocation information must be
provided in the PEIM image to allow FV store software to relocate the image to a different location
than it is compiled
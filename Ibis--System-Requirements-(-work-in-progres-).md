The Intraoperative Brain Imaging System (IBIS) is an open source image-guided neurosurgery (IGNS) platform that replicates most of the basic functionality of it commercial counterparts while allowing for rapid development of new techniques. The platform focuses on intraoperative imaging such as tracked ultrasound and improved visualization through the use of augmented reality. 
For more information on IBIS we suggest reading the paper "IBIS: an OR ready open-source platform for image-guided
neurosurgery" by Simon Drouin et all[1].

# Hardware and Software  Requirements.

IBIS can easily be compiled for all major operating systems (Linux, OSX, Windows2) using the
CMake cross-platform build program. The required version of external dependencies like ITK, VTK and OpenCV is
automatically downloaded and compiled as part of the build process. [1]

## The system requirements for IBIS include:

- Windows 10 64bit, MacOS  > 10.6, or Ubuntu 20.04
- 4GB of memory
- recommended dedicated graphics with at least 1GB or memory required only if you need registration and volume reconstruction
- multi-core or multi-CPU setup useful

#  Additional Software

## PlusToolkit

In order to support a much larger range of hardware devices, we have developed a module (IbisHardwareModuleIGSIO) that can receive data from any OpenIGTLink-compatible device, most commonly the [Plus Toolkit](https://plustoolkit.github.io/). The Plus Toolkit is an external executable that support communication with a wide variety of hardware devices and transmits the data to clients using a generic protocol: OpenIGTLink. Using this protocol, IBIS is able to connect to the PlusToolkit program and recover the data. See [Hardware Support in IBIS](https://github.com/IbisNeuronav/Ibis/wiki/Hardware-support-in-Ibis)

## Qt

Version 5.12.8 or 5.12.9

## OpenCl
Version 1.2

# Supported Operating Systems

## Windows 10

This is our base platform as the PlusToolkit has the largest set of hardware drivers, allowing IBIS to work with devices such as US machines, tracking
systems or surgical microscopes.

## Ubuntu 20.04 and MacOS 

PlusToolkit has very limited number of hardware drivers for these operating system. Still IBIS can be used to prepare data before going to the operating room and to make a post-operational review.
 



1.Drouin S, Kochanowska A, Kersten-Oertel M, Gerard IJ, Zelmann R, De Nigris D, et al. . IBIS: an OR ready open-source platform for image-guided neurosurgery. Int J Comput Assisted Radiol Surg (2017) 12:363–78. 10.1007/s11548-016-1478-0 - DOI - PubMed
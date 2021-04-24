# Packaging
The approach of creating .deb files is selected for packaging and distributing the tool due to incompatibility issues of some python packages with windows. Hence, windows users must deploy the tool through WSL 2. See [here](https://www.configserverfirewall.com/windows-10/windows-subsystem-for-linux-2/) how to enable WSL.
## Procedure
The packaging procedure must be done in a Linux machine with a docker client installed.
### Prerequisites
* Docker client 
* [dh-virtualenv](https://dh-virtualenv.readthedocs.io/en/1.2.1/)

 the instructions in [dh-virtualenv cookbook](https://dh-virtualenv.readthedocs.io/en/1.2.1/howtos.html#multi-platform-builds-in-docker)

https://sourceforge.net/projects/vcxsrv/

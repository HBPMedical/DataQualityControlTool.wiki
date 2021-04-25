# Packaging

## Windows
### Prerequisites
* python3 latest version (not Microsoft Store version)
* include python executable in PATH system

1. Clone or unzip the code in a Windows machine folder.
2. Create a virtual enviroment
```
python -m venv <name of virutalenv>
```
4. activate the virtualenv
5. install wheel package, the requirements.txt (remove the pytest and weasyprint from it) and pyinstaller
```
pip install wheel
pip install -r requirements.txt
pip install pyinstaller
```
6. update paths in added_files list .spec file
7. run pyinstaller 
```
pyinstaller qcguiexe.spec
``` 

## Ubuntu

* Docker client 
* [dh-virtualenv](https://dh-virtualenv.readthedocs.io/en/1.2.1/)

 the instructions in [dh-virtualenv cookbook](https://dh-virtualenv.readthedocs.io/en/1.2.1/howtos.html#multi-platform-builds-in-docker)

https://sourceforge.net/projects/vcxsrv/

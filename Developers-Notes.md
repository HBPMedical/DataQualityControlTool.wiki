# Packaging

## Windows
### Prerequisites
* python3 latest version (not Microsoft Store version)
* include python executable in PATH system
* NSIS - [Nullsoft Scriptable Installer](https://nsis.sourceforge.io/Download) for making a self-extract installer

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
pyinstaller qctoolgui_windows.spec
``` 
8. Zip the dist\MipDataQualityControlTool folder
9. use the NSIS to create a self-extract installer

## MacOS
1. install homebrew
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
2. Install Python, cairo, Pango and GDK-PixBuf using Homebrew:
```bash
brew install python3 cairo pango gdk-pixbuf libffi
```

## Ubuntu

* Docker client 
* [dh-virtualenv](https://dh-virtualenv.readthedocs.io/en/1.2.1/)

 the instructions in [dh-virtualenv cookbook](https://dh-virtualenv.readthedocs.io/en/1.2.1/howtos.html#multi-platform-builds-in-docker)

https://sourceforge.net/projects/vcxsrv/

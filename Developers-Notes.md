# Packaging

## Windows
### Prerequisites
* Python 3.5 or higher
* penv
1. Clone the repo in a local folder or download and extract the zip file from the github repo.
2. Create a python virtual environment
```bash
python -m venv /path/to/virtualenv/name
```
3. Activate the virtual enviroment by running the activate.bat file in /path/to/virtualenv/name/Scripts/activate.bat
4. Install Pyinstaller package.
```bash
pip install pyinstaller
```
5. Install the requirements python packages. In the main code folder give:
```bash
pip install -r requirements.txt
```
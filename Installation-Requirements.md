## Ubuntu
If you already have python 3.9+ installed skipt to step 2

1. Install Python
```
sudo add-apt-repository ppa:deadsnakes/ppa 
sudo apt update 
sudo apt install python3.9 
```
Use the command `python3.9 -V ` to verify that the installation was successful

2. Install Python dependencies
```
python3.9 -m pip install -r requirements.txt
```
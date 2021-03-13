# On Ubuntu 20.04

## bramu 
The advised Python version is 3.7 but the code might work with a higher version. 
It is advised to create a new virtual environment.
One can do so with Anaconda:

`conda create -n bramu python=3.7`

`conda activate bramu`

## Dependencies
Some dependencies are tricky to install without Anaconda.

`conda install numpy seaborn pyqt`

`conda install -c conda-forge vispy`

`pip install python-osc pylsl`

## Sonic Pi
Ubuntu users are redirected to [this thread](https://in-thread.sonic-pi.net/t/sonic-pi-3-2-2-deb-file-for-ubuntu-20-04/3762).

## Activate the EEG stream
One needs to install [muselsl](https://github.com/alexandrebarachant/muse-lsl).

`pip install muselsl`

Then run in a terminal:

`muselsl list`

If your Bluetooth finds your Muse, you should have a MAC address. 

`muselsl stream --address <your mac address>`



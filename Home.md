# Tello and RMTT SDK by ErnGusMik

Last revision: v2.4.1 <br />
For version history, please refer to [VERSIONS.md](https://github.com/ErnGusMik/python-tello/blob/main/VERSIONS.md)
## Getting Started
### Installation 
```console
user@os$ pip install tello-sdk
```
Only Windows and Mac are supported.
### Configuration
```python
import tello_sdk
tello = Tello()
```
### Usage 
```python
tello.init()
```

* Call `tello.init()` every time the script runs.
* To see the advanced setup guide, please refer to the [advanced setup page](https://github.com/ErnGusMik/python-tello/wiki/Advanced-setup)
* To see more on how to use our SDK, please take a look at our Wiki (on the right)
### License
Licensed under the MIT license.
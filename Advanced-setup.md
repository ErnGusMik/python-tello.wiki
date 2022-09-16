# Advanced setup

### Install a specific version of the tello-sdk
```console
user@os$ pip install tello-sdk==VERSION_NUMBER
```
* All available versions are listed [here](https://pypi.org/project/tello-sdk/#history)
* VERSION_NUMBER should be replaced by the version you want to install.

### Turn logging in the console off
```python
tello = Tello(
    log_in_console=False
)
```
* On by default.
* To display debug messages (for when problems happen), turn logging in the console to `False`.
* Info, Warning, Error and Critical messages are displayed in the console when `log_in_console` is True.

### Turn helpful tips off
```python
tello = Tello(
    tips=False
)
```
* On by default. 
* Tips are displayed using `print()` not using `logging`.
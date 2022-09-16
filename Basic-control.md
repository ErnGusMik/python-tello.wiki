* To see basic movement control, go to [Basic movement control](https://github.com/ErnGusMik/python-tello/wiki/Basic-movement-control)


### Initialize SDK mode
```python
tello.init()
```
Possible responses: `ok` / `error`
* Must be run **every** time the script runs to avoid error


### Automatic takeoff
```python
tello.takeoff()
```
Possible responses: `ok` / `error`


### Takeoff when tossed
```python
tello.throw_fly()
```
Possible responses: `ok` / `error`
* Gently toss the drone forwards from your hand, when `ok` is received (as a response)
* Make sure the path (at least 100cm) is clear in front of you!


### Automatic landing
```python
tello.land()
```
Possible responses: `ok` / `error`


### Emergency: stop motors immediately
```python
tello.emergency()
```
Possible responses: `ok` / `error` <br />
Parameters:
* reason: string, *optional*. Reason for stopping all motors. (default: 'No reason provided')


### Turn motors on
```python
tello.motors_on()
```
Possible responses: `ok` / `error`
* Turns motors on low RPM (rotation per minute). Drone will not fly.
* Can be used for cooling while stationary.


### Turn motors off
```python
tello.motors_off()
```
Possible responses: `ok` / `error`
* Use this after using the `tello.motors_on()` function
* Use `tello.land()` to land the drone, not this.

### Hover
```python
tello.hover()
```
Possible responses: `ok` / `error`
* Stops moving, hovers in place.


### Reboot/restart
```python
tello.reboot()
```
Possible responses: `ok` / `error`
* Drone will restart (unless response is `error`), and it will take some time.
* You will need to reconnect to the drone's WiFi after rebooting.
### Turn mission pad detection on/off
```python
tello.set_mission_on()
# OR
tello.set_mission_off
```
Possible responses: `ok` / `error`

---
### Set mission pad detection direction
```python
tello.set_mission_direction(x)
```
Possible responses: `ok` / `error` <br />
Parameters:
* x: integer. Direction to detect mission pads -- downwards: `0`, forwards: `1` or both: `2`

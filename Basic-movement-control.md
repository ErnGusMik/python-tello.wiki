### Go up/down
```python
tello.up(x)
# OR
tello.down(x)
```
Possible responses: `ok` / `error` <br />
Parameters:
* x: integer. Distance to go up/down in cm.

---
### Go forwards/backwards
```python
tello.forward(x)
# OR
tello.back(x)
```
Possible responses: `ok` / `error` <br />
Parameters:
* x: integer. Distance to go forwards/backwards in cm.

---
### Go left/right
```python
tello.left(x)
# OR
tello.right(x)
```
Possible responses: `ok` / `error` <br />
Parameters:
* x: integer. Distance to go left/right in cm.

---
### Rotate
```python
tello.rotate(direction, degrees)
```
Possible responses: `ok` / `error` <br />
Parameters:
* direction: string. Direction in which the drone should rotate -- clockwise: `'cw'` or counter-clockwise: `'ccw'`
* degrees: integer. Amount of degrees the drone should rotate -- `1` to `360`.

---
### Flip
```python
tello.flip(direction)
```
Possible responses: `ok` / `error` <br />
Parameters:
* direction: string. Direction in which the drone will flip -- left: `'l'`, right: `'r'`, forwards: `'f'`, or backwards: `'b'`.


---
* To see more advanced functions, go to [Advanced Movement Control](https://github.com/ErnGusMik/python-tello/wiki/Advanced-movement-control)
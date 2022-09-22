### Turn video receiving on/off
```python
tello.video_stream_on()
# OR
tello.video_stream_off()
```
Possible responses: `ok` / `error` <br />

---
### Set frames per second (FPS)
```python
tello.fps(fps)
```
Possible responses: `ok` / `error` <br />
Parameters:
* fps: string. FPS of videos: `'high'` or `'h'` -- 30 FPS, `'medium'` or `'m'` -- 15 FPS, `'low'` or `'l'` -- 5 FPS.

---
### Set video stream resolution
```python
tello.set_resolution(resolution)
```
Possible responses: `ok` / `error` <br />
Parameters:
* resolution: string. Video stream resolution -- `'h'` or `'high'` for 720P, or `';'` or `'low'` for 480P.

---
### Set video stream bitrate
```python
tello.set_bitrate(bitrate)
```
Possible responses: `ok` / `error` <br />
Parameters:
* bitrate: integer. Video stream bitrate in Megabytes per second (Mbps)-- `1` to `5` or `0` for automatic.

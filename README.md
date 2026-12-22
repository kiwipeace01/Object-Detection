# Ball detection

Finds green balls in a live camera feed and says where they are, so that a robot can react to them. We built it with Python and OpenCV in February 2020 as the first task for Technocrats Robotics, our university's robotics team. The team was [AnikaJagati](https://github.com/AnikaJagati), [koushiki2001](https://github.com/koushiki2001) and me.

## How it works

For every frame, `webtest.py`:

1. keeps only the green parts of the picture and finds their outlines
2. draws a circle around each outline with a radius over 20 pixels, and counts it as a ball
3. works out which quarter of the frame each ball is in, and how much of the frame the balls fill
4. sends a `1` over the serial port when it finds a ball
5. shows the marked-up video on a web page

## Files

| file | what it is |
|---|---|
| `webtest.py` | the final version |
| `templates/index1.html` | the web page for the video |
| `earlier/contour.py` | a trial of the outline method |
| `earlier/final.py`, `earlier/video.py` | earlier versions that look for circles directly, with a Hough transform |
| `earlier/test3.py` | the first test, on a single photo |

## Run it

Needs Python 3, a camera, and a device on the serial port `/dev/ttyACM0`.

```bash
pip install opencv-python numpy imutils flask pyserial
flask --app webtest run
```

Then open http://127.0.0.1:5000.

## Related paper

In 2021 I co-wrote [Comparative analysis of deep learning image detection algorithms](https://link.springer.com/article/10.1186/s40537-021-00434-w) in the Journal of Big Data. It compares SSD, Faster R-CNN and YOLOv3, three ways to find objects in pictures. This project is older and does not use deep learning.

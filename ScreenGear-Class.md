# ScreenGear :gear: 

**This Class provides a high-level multi-threaded wrapper around [Python-mss](https://github.com/BoboTiG/python-mss) library** which enables us to easily define an area on the computer screen or an open window to record the live screen high-speed frames and thereby pipeline those frames to any application at expense merely any latency all in a single framework. This Class also supports direct mss parameter manipulations given us flexible control over the input. 

---

### Important: :warning:  

* **Remember: This feature/Class as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**

* **Python-mss drops support for legacy `Python 2.7` in the latest release (Related [PR](https://github.com/BoboTiG/python-mss/pull/99#issue-248984666)). _Therefore latest Python-mss/ScreenGear may not work with python 2.7 builds, but you can surely try older versions of mss instead at your own risk!_**

---

&nbsp; 

## Importing:

You can easily import this class into your python project as follows:
```python
from vidgear.gears import ScreenGear
```

&nbsp; 

## Usage: :hammer: 

### Firstly, Kindly clone and install the `testing` branch as follows:

```sh
git clone git clone https://github.com/abhiTronix/vidgear.git
cd testing
git checkout testing
sudo pip install .
cd
```

### 1. Using ScreenGear Class with OpenCV

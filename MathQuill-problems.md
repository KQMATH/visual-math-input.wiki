Following are the results from the conducted mobile tests. The tests are based on manual UI tests with the use of [quickstart.html](https://github.com/mathquill/mathquill/blob/master/quickstart.html) included in the Mathquill GitHub repo.

| Problem description | MathQuill build | Mobile device(s) | OS(s) | Browser(s) | Severity |
| ------- | --------------- | ---------------- | ----- | ---------- | -------- |
| On initial input focus/select, the screen is zoomed way to close inn on the input field. | Master [23a0e88](https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a) 06.10.2018 | <ul><li>Samsung Galaxy S6</li><li>Samsung Galaxy S7</li></ul> | <ul><li>Android Oreo 8.0</li><li>Android Nougat 7.0</li></ul> | <ul><li>Chrome</li><li>Mozilla Firefox</li></ul> | Low |
| When **3D touch** is invoked (special cursor-moving functionality for iPhone), the input field turns unresponsive. | Master [23a0e88](https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a) 06.10.2018 | iPhone 6s | iOS 12.0 | Safari | Moderate |
| If **emojis** are used (not intentionally), input turns not responsive. Further, it is hard/impossimbl to make the input field unselected and hide the keyboard without a page reload. | Master [23a0e88](https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a) 06.10.2018 | iPhone 6s | iOS 12.0 | Safari | Moderate |


**Fix for most encountered issues**:  
When issues are encountered, the input field needs to be deselected and selected again to resume operability
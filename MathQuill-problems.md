Following are the results from the conducted mobile tests. The tests are based on manual UI tests with the use of [quickstart.html](https://github.com/mathquill/mathquill/blob/master/quickstart.html) included in the Mathquill GitHub repo.

| Mobile type | OS           | MathQuill build | Summary      | Problems encountered |
| ----------- | ------------ | --------------- | ------------ | -------------------- |
| iPhone 6s   | iOS 12.0     | Master [23a0e88](https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a) | Functional | <ul><li>When **3D touch** is invoked (special cursor-moving functionality for iPhone), the input field turns unresponsive.</li><li>If **emojis** are used (not intentionally), input turns not responsive. Further, it is hard to make the input field unselected and hide the keyboard. </li></ul>|
| Samsung Galaxy S6 | Android Nougat 7.0 | Master [23a0e88](https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a) | Functional | <ul><li>On initial focus/select, the screen is zoomed way to close the input field.</li></ul> |
| Samsung Galaxy S7 | Android Oreo 8.0 | Master [23a0e88](https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a) | Functional |  |

**Fix for most encountered issues**:  
When issues are encountered, the input field needs to be deselected and selected again to resume operability
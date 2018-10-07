Following are the results from the conducted mobile tests. The tests are based on manual UI tests with the use of [quickstart.html](https://github.com/mathquill/mathquill/blob/master/quickstart.html) included in the Mathquill GitHub repo.

<table>
  <th>Problem description</th>
  <th>MathQuill build</th>
  <th>Mobile device(s)</th>
  <th>OS(s)</th>
  <th>Browser(s)</th>
  <th>Severity</th>
  <th>Status</th>
  <tr>
    <td rowspan="2">On initial input focus/select, the screen is zoomed way to close inn on the input field.</td>
    <td rowspan="2">Master <a href="https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a">23a0e88</a> 06.10.2018</td>
    <td>Samsung Galaxy S6</td>
    <td>Android Oreo 8.0</td>
    <td>Mozilla Firefox</td>
    <td rowspan="2">Low</td>
    <td rowspan="2">Unresolved</td>
    </tr>
    <tr>
    <td>Samsung Galaxy S7</td>
    <td>Android Nougat 7.0</td>
    <td>Chrome</td>
  <tr>
    <td>When <b>3D touch</b> is invoked (special cursor-moving functionality for iPhone), the input field turns unresponsive.</td>
    <td>Master <a href="https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a"> 23a0e88</a> 06.10.2018</td>
    <td>iPhone 6s</td>
    <td>iOS 12.0</td>
    <td>Safari</td>
    <td>Moderate</td>
    <td>Unresolved</td>
  </tr>
  <tr>
    <td>If <b>emojis</b> are used (not intentionally), input turns non-responsive. Further, it is hard/impossimbl to make the input field unselected and hide the keyboard without a page reload.</td>
    <td>Master <a href="https://github.com/mathquill/mathquill/commit/23a0e88c80c79514ffc30ead490bd880306bce2a"> 23a0e88</a> 06.10.2018</td>
    <td>iPhone 6s</td>
    <td>iOS 12.0</td>
    <td>Safari</td>
    <td>Moderate</td>
    <td>Unresolved</td>
  </tr>
  <tr>
    <td rowspan="2">Sporadically (about 50%) unresponsive input field on initial input focus/selection.</td>
    <td rowspan="2">Release <a href="https://github.com/mathquill/mathquill/releases/tag/v0.10.1" >v0.10.1</a></td>
    <td>Samsung Galaxy S6</td>
    <td>Android Oreo 8.0</td>
    <td>Chrome</td>
    <td rowspan="2">Severe</td>
    <td rowspan="2">Resolved in latest version (06.10.2018).</td>
    </tr>
    <tr>
    <td>Samsung Galaxy S7</td>
    <td>Android Nougat 7.0</td>
    <td>Mozilla Firefox</td>
  </tr>
</table>

**Fix for most encountered issues**:  
When issues are encountered, the input field needs to be deselected and selected again to resume operability
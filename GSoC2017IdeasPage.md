# Summer of Code 2017 Liquid Galaxy Project Ideas Page

<img src='http://lh4.googleusercontent.com/_jn_v5gODYp0/TXs9ZPRUX8I/AAAAAAAABMM/j14uYIzVTR4/s800/sf-pano-1024.jpg' width='800' height='252'>

## What is Liquid Galaxy and the Liquid Galaxy Project?

Liquid Galaxy is a remarkable panoramic system that is tremendously compelling. It started off as a Google 20% project to run <a href='http://earth.google.com/'>Google Earth</a> across a small cluster of PC's and it has grown from there! Open source applications such as the MPlayer video player have been extended to run on Liquid Galaxy.<br>
<br>
Liquid Galaxy hardware consists of one or more computers driving multiple displays. Liquid Galaxy applications have been developed using a master/slave architecture. The view orientation of each slave display is configured in reference to the view of the master display. Navigation on the system is done from the master instance and the location on the master is broadcast to the slaves over UDP. The slave instances, knowing their own locations in reference to the master, then change their views accordingly.<br>
<br>
The Liquid Galaxy Project, while making use of Google Earth software, does not develop the Google Earth code-base itself. Google Earth is not open source software, although it is free (as in beer). Instead, the Liquid Galaxy Project works on extending the Liquid Galaxy system with open source software both improving its administration and enabling open source applications, so that content of various types can be displayed in the immersive panoramic environment.<br>
<br>
<img src='https://developers.google.com/open-source/gsoc/images/gsoc2016-sun-373x373.png' align='right'>
<h2>What kinds of skills or experience should you bring?</h2>

<ul><li>Programming in JavaScript and/or systems programming in C/C++, Python or other languages.<br>
</li><li>Linux system development, especially input devices and/or X.Org<br>
</li><li>Experience with Google Earth environment, including KML or other geospatial formats.<br>
</li><li>Technical experience with other panoramic display or panoramic content systems.</li></ul>

### What resources are available to help you?

Although we expect students will have enough hardware themselves (or through their school) to develop their project, in some circumstances we may be able to assist with loans of equipment. We can certainly arrange visits to Liquid Galaxy systems if one is in your area.<br>

## Suggested GSoC 2017 Project Ideas

We have plenty of great things you could work on! Here are our top needs, also make sure to check our complete <a href='IdeasPage'>Ideas Page</a>.<br>

### Enabling applications for Liquid Galaxy

<img src='http://lh3.googleusercontent.com/_jn_v5gODYp0/TXs78hkdHEI/AAAAAAAABME/ecZRp8djx-o/lg-rig1small.png' align='right'>
Getting other applications to work on Liquid Galaxy is always valuable to the Galaxy community. A good example of an application we have one our list is the open source virtual globe <a href='http://cesiumjs.org/'>Cesium</a>. If you have experience coding with Cesium or are willing to learn, please talk to us.<br>
<br>
<i>Skills: developer experience with an app or engine that could benefit from working on Liquid Galaxy.</i>

### Enabling WebVR for Liquid Galaxy

VR in the browser is an exciting area of development for immersive visualisation. We can run a browser on each screen of a Galaxy cluster, a WebVR 'VRDisplay' that described the Galaxy display cluster would be an awesome addition to our software environment. <br>
<br>
<i>Skills: JavaScript and API's, experience with WebVR application building.

### Improving Navigation & Control

The primary controller on Liquid Galaxy installations is the 3DConnexion SpaceNavigator, which is a fantastic controller but does take some getting used to.  We are especially keen to see SpaceNavigator control implemented with HTML5 GamePad API and web-based 3D apps like Cesium or WebGL demos.<br>
<br>
<i>Skills: JavaScript, trigonometry.</i>

### Improved handling of panoramic content

Liquid Galaxy is a fantastic platform for viewing panoramic image and video content. Our current tools for viewing panoramic content can always benefit from new ideas and features. We are looking for students willing to work software such as <a href='Peruse_a_Rue'>Peruse-a-Rue</a> and <a href='https://github.com/mpetroff/pannellum'>Pannellum</a>.<br>
<br>
<i>Skills: a good understanding of panoramic imagery and projections, programming experience in whatever tool you think will get the job done!</i>

<img src='https://lh3.googleusercontent.com/ZGQH04lc2mYmw1JEx0Jvwiardw5H6cwrmRhSj75pSKF6r1FRwwYUBUIBnTE6n5uY071XV7__mmVDKdV6B1tEpUQwFNYnt1HBfxiz3Hrqbw99HUFQKVFnht11EkPz70xCtuhFlCi3' align='right' width='400'>

### Bringing other applications and system capabilities to Liquid Galaxy

Put on your thinking cap and come up with a novel application for immersive visualisation on Liquid Galaxy! Examples:<br>
<br>
<ul><li>Google will soon <a href="https://maps-apis.googleblog.com/2017/01/open-sourcing-google-earth-enterprise.html">open-source the Google Earth Enterprise Engine</a>, a project that investigated the opportunities for closely coupling a content server to the Galaxy display would definitely be interesting.</li></ul>

<ul><li>Multi-screen multi-user Google Hangouts. We'd love to see a multi-screen immersive video conferencing running on Liquid Galaxy using Google Hangouts or WebRTC.</li></ul>

<ul><li>Interactive games using Google Earth or Street View environment, geography quiz's, hide and seek games, such as GeoGuessr.</li></ul>

<ul><li>VJ'ing software development or integration, for which the Liquid Galaxy will be a most impressive platform.</li></ul>

<ul><li>Automated setup and tools for quickly calibrating offsets for the displays on the system.</li></ul>

<i>Various skills required: JavaScript, Hangout API, HTML5, WebRTC.</i>

## Interested? What you have to do next...

If you want to participate in GSoC either as a student developer or mentor, contact us in our freenode IRC channel, #liquid-galaxy, or email <a href='mailto:lg-gsoc@endpoint.com'>lg-gsoc@endpoint.com</a>.<br>
<br>
Good Luck!<br>
<br>
<i>Andrew Leahy & Andreu Ibanez (Liquid Galaxy Project GSoC Organizers)</i>
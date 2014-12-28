[WebRTC](http://www.webrtc.org) is a standard for peer to peer communication between browser using web applications. This connection can be leveraged to send data directly between user or to provide a video / voice chat as part of your web application. There are no additional plugins needed. Currently all major browsers and their respective mobile versions support this standard, such as Mozilla Firefox, Google Chrome or Opera. Internet Explorer is planning to support it.

The WebRTC demonstration shows you how you can implement a WebRTC application. You can test it as follows:
* Start the application using the [[Development|development]] instructions
* Have (at least) two notebooks, tablets or smartphone connected via WiFi or another network
* Open the application in the browser: http://localhost:8080 (or the respective IP address of the server where the application is running)
* Use on one computer the login "johndoe" and on the other one "foobar". They have the same password "password".
* Select in the Menu the "WebRTC" item and allow access to your camera and microphone
* Click "Join Video/Voice Chat"
* You will now see your own video. 
* Do the same on the other computer
* You should see now the video/voice from the other computer in the web application
* You can now have a video/voice communcation
* A peer to peer text chat is supported as well: Simply send text in the provided textbox

The following screenshot shows the WebRTC application. The upper video is from "johndoe" on a notebook and the lower video is from "foobar" running on a tablet. "Foobar" wrote a peer to peer message to "johndoe" with the content "test".

![WebRTC application](https://raw.githubusercontent.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/webrtc.png)
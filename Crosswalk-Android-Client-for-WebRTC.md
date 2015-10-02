Its very easy to make DoConf WebRTC based android client by using CrossWalk. In this article we explained how to make your Android App by using Crosswalk.


#####Convert Existing DoCOnf WebRTC Enabled WebSite into Android App

* Step 1: Build a Responsive Web Site and integrate DoConf WebRTC, as per your requirement.
* Step 2: Make sure your website is working good in both Mobile and Tablets.
* Step 3: Install [Intex XDK](https://software.intel.com/en-us/intel-xdk). 
* Step 4: Select New Project from Intex XDK, and from Templates, you can choose Blank -> Standard HTML5 Project or HTML5 + Cordova 
* Step 5: Add the following code under `<body>` `</body>` tag.

        <script>
           window.location = "https://youdomain.com/";
        </script>

* Step 6: Goto Build Settings by clicking Project Menu, and add the following values in "Add Permission" box

       `CAMERA;RECORD_AUDIO`

Note: Also you can make other changes, such as Name, icon, version, etc...

* Step 7: Goto Build, and choose Cordova for Android

Thats it!, your DoConf WebRTC Enabled android app is ready.

#####Using Intel XDK to build your HTML5 + DoConf WebRTC Enabled App

* From Step 3 Follow the steps
* In Step 5 Write your own project in Intel XDK Itself.

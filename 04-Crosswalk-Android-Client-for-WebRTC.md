Its very easy to make DoConf WebRTC based android client by using Crosswalk. In this article we explained how to make your own Android App by using Crosswalk.


#####Convert Existing DoConf WebRTC Enabled website into Android App

* Step 1: Build a Responsive Website and integrate DoConf WebRTC as per your requirement.
* Step 2: Make sure your website is compatible in both Mobiles and Tablets.
* Step 3: Install [Intel XDK](https://software.intel.com/en-us/intel-xdk). 
* Step 4: Select New Project from Intel XDK and from Templates. You can choose Blank -> Standard HTML5 Project or HTML5 + Cordova 
* Step 5: Add the following code under `<body>` `</body>` tag.

        <script>
           window.location = "https://youdomain.com/";
        </script>

* Step 6: Go to Build Settings by clicking Project Menu and add the following values in "Add Permission" box

       `CAMERA;RECORD_AUDIO`

Note: Also you can make other changes such as name, icon, version, etc...

* Step 7: Go to Build and choose Cordova for Android.

That`s it! your DoConf WebRTC Enabled android app is ready.

#####Using Intel XDK to build your HTML5 + DoConf WebRTC Enabled App

* Follow the steps from Step 3
* In Step 5 Write your own project in Intel XDK Itself.

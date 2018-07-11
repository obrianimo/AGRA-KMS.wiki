This page describes how to change the background image on the AGRA-KMS server.  The images, stylesheet, and javascript for the site can be found in the `app/assets` directory within the application.  

* To change the background image, copy the image file into the `app/assets/images/agra-kms directory`.
* Edit the stylesheet file named `app/assets/stylesheets/agra-kms/_home.scss`
* Find the line which specifies the background image, for example:

**background: image_url('agra-kms/yams.jpg') no-repeat center center fixed;**

* change "yams.jpg" to the name of the new image file, for example:

**background: image_url('agra-kms/AGRA_791.jpg') no-repeat center center fixed;**

* Save your changes and view the home page on the site
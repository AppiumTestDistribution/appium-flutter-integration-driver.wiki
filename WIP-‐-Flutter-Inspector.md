Locator strategy, in the context of software development and test automation, refers to the method or approach used to identify and locate elements within a user interface (UI). Elements can include buttons, text fields, images, and other interactive components of a software application.

The driver supports finding elements in a Flutter context using the following locators:

text
semantics label
type
key

We need to first start the flutter inspector and to do that, navigate to the code repo and run the command 
`flutter run` make sure the devices are connected/booted. 

Once flutter builds the app on your device you should see a inspector debug URL in your terminal. 
![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/7bb02794-da8b-4147-b1f9-d5fadb089d05)

Open the URL in your browser `http://127.0.0.1:9102?uri=http://127.0.0.1:62526/ntjLFgTSVH4=/`

![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/336fbd1f-5e64-444e-8f83-79d6d00dcad1)

Click on flutter inspector from the header tab. You should start to see Application tree. 

![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/d7073d31-fb45-4996-a87f-f35b0879f8c0)


1. By Text: 

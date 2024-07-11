## Flutter Inspector

The Flutter Inspector is an essential tool in the Appium Flutter integration driver for identifying UI elements. 

### Steps to Use Flutter Inspector

1. **Run Your Flutter App**
   - Connect your device and run your app using `flutter run`.
      Once flutter builds the app on your device you should see a inspector debug URL in your terminal. 
![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/7bb02794-da8b-4147-b1f9-d5fadb089d05)


2. **Access Inspector URL**
   - Note the debug URL provided in the terminal. 
   - Open the URL in your browser `http://127.0.0.1:9102?uri=http://127.0.0.1:62526/ntjLFgTSVH4=/`

     ![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/336fbd1f-5e64-444e-8f83-79d6d00dcad1)
   - Click on flutter inspector from the header tab. You should start to see Application tree. 

     ![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/d7073d31-fb45-4996-a87f-f35b0879f8c0)

### Locator Strategies

Use the Flutter Inspector to identify elements using:
- **Text**
- **Semantics Label**
- **Type**
- **Key**

### Benefits

The inspector simplifies locating elements for automation testing, ensuring accurate and efficient test script creation.


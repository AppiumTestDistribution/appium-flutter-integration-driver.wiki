## Flutter Inspector

The Flutter Inspector is an essential tool in the Appium Flutter integration driver for identifying UI elements.

### Steps to Use Flutter Inspector

1. **Run Your Flutter App**
   - Connect your device and run your app using `flutter run`. Once the app builds, you should see an inspector debug URL in your terminal. 
     ![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/7bb02794-da8b-4147-b1f9-d5fadb089d05)

2. **Access Inspector URL**
   - Note the debug URL provided in the terminal.
   - Open the URL in your browser (e.g., `http://127.0.0.1:9102?uri=http://127.0.0.1:62526/ntjLFgTSVH4=/`).
     ![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/336fbd1f-5e64-444e-8f83-79d6d00dcad1)
   - Click on Flutter Inspector from the header tab to see the application tree.
     ![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/d7073d31-fb45-4996-a87f-f35b0879f8c0)
   - Click on "Select Widget Mode" and select the element on the device. Navigate to "Widget Details Tree" to see information about the element.
     ![image](https://github.com/AppiumTestDistribution/appium-flutter-integration-driver/assets/4045041/fa9c20c0-1b9f-489d-b17b-abe0a8e2ee2c)

### Locator Strategies

Use the Flutter Inspector to identify elements using:
- **text**
- **semantics label**
- **type**
- **key**

Consider the login button from the image:
- For element by text, use the value from "Text," which is "Login."
- For element by semantics label, use the value from the label under "Semantics."
- For element by type, use the value "ElevatedButton."
- For element by key, use the value "LoginButton."

### Benefits

The inspector simplifies locating elements for automation testing, ensuring accurate and efficient test script creation.
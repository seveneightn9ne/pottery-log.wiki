It appears that the web interface for React-Native is still in beta and still being created. As such, when attempting to run the application through the web it displays an error.

When running on the web getting this error to start with

Module not found: Can't resolve 'react-native-web/dist/exports/ActivityIndicator'
This error can be resolved by installing the react-native-web package

npm install react-native-web
Unfortunately this then complains about

Module not found: Can't resolve 'react-native-web/dist/exports/AsyncStorage'
As the web interface is still in beta, there are some components not quite completed. Apparently this module was most recently in version 0.11.7 of the reactive-native-web, and not in the newer versions.

npm install "react-native-web@0.11.7"
[https://stackoverflow.com/questions/59565289/asyncstorage-module-not-found-in-expo-build-notifications]

Something custom will need to be done for the following in the web interface
* ActivityIndicator (used for import/export)
* DatePicker
* Alert (raise messages for numerous situations)
* Animated (Keyboard Aware Scroll View)
* AppRegistry (registerRootComponent)
* perhaps more ...

Unfortunately this previous version didn't support DatePicker which we also use.

As such, to use the web interface we will either need to do some conditional work arounds to support it, or just wait until react-native-web finishes the support of the web interface.

https://github.com/creativetimofficial/argon-react-native/issues/17
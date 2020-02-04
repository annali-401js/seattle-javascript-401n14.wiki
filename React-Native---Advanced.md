# React Native - Advanced

## [Introduction to react native deployments](https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7)
- How to Update
   - Over-the-Air (OTA)
      - You send an update out, the user downloads it, and the app updates — much like the web
   - App Store
      - If you don’t want to send an update OTA or you’ve made a change that requires it (more on that later), you 
        can update via the app store. Doing so means you use the regular tools (either iTunes Connect or Google 
        Play Developer Console) to upload a new .ipa or .apk
      - You’re shipping 100% new code and you can do anything at this point. It also means you have to go through 
        the usual review process & waiting period.

## [react native deployment checklist](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed)
- Throughly test your app! Uploading a new version of your app isn’t quite as fast as it is on the web so you really want to make sure your app isn’t going to crash 

## [react native device specific coding](https://facebook.github.io/react-native/docs/platform-specific-code)
## React-native 공부하자~!

### start React-native with expo<br>
`npm install -g expo-cli`<br>
make project<br>
`expo init "project"`<br>
run code<br>
`npm start` <br>

### start React-native(mac)<br>
install dependencies<br>
`brew install node`<br>
`brew install watchman`<br>
`npm install -g react-native-cli`<br>
make project<br>
`react-native init "project"`<br>
run ios code<br>
`react-native run-ios`<br>
run android code<br>
`react-native run-android`<br>

### package <br>
`npm install --save native-base`<br>
`npm install --save @expo/vector-icons`<br>
`npm install --save react-navigation`<br>

### add StackNavigator to App (fix version error)
```
const AppStackNavigator = createStackNavigator({
 Main: {
  screen: MainScreen
 }
})

const AppStack = createAppContainer(AppStackNavigator);

export default class App extends Component{
 render(){
  return(
   <AppStack/>
  );
 }
}
```

### Unable to find module for DevLoadingView
fix error<br>
`Reloads (cmd-R)`<br>
  
### Screen 





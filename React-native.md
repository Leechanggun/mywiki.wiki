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

`const AppStackNavigator = createStackNavigator({`<br>
>`Main: {`<br>
>`screen: MainScreen`<br>
`}`<br>
`})`<br>
`const AppStack = createAppContainer(AppStackNavigator);`<br>
`export default class App extends Component{`<br>
 `render(){`<br>
  `return(`<br>
   `<AppStack/>`<br>
  `);`<br>
 `}`<br>
`}`<br>
  
### Screen 





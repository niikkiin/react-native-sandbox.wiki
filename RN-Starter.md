### Section 1 Getting Started

- To setup:
  - Install packages using `npm i`
  - Run the project using `expo start`

### Section 2 Working with Content

- Text component in `react-native`

  - component to wrap texts

  ```JSX
  import React from 'react';

  import { Text, View } from 'react-native';

  const ComponentsScreen = () => {
    return (
      <View>
        <Text>Getting started with react native!</Text>
      </View>
    );
  };
  ```

- Stylesheet component in `react-native`

  - component to add basic styling

  ```JSX
  import React from 'react';

  import { Text, StyleSheet, View } from 'react-native';

  const ComponentsScreen = () => {
  const name = 'Nikki';
  return (
  	<View>
  		<Text style={styles.textStyleTwo}>My name is {name}</Text>
  	</View>
  );
  };

  const styles = StyleSheet.create({
   textStyleTwo: {
     fontSize: 20,
   },
  });
  ```

- To show our screen in the app

  - import path to `App.js`
  - Stack navigator is a little object that decides what content shows in a screen

  ```JSX
  import { createStackNavigator, createAppContainer } from 'react-navigation';
  import HomeScreen from './src/screens/HomeScreen';
  import ComponentsScreen from './src/screens/ComponentScreen';

  const navigator = createStackNavigator(
  {
    Home: HomeScreen, // Home is the navigator name
    Components: ComponentsScreen,
  },
  {
    initialRouteName: 'Home', //should have same spelling with the navigator name
    defaultNavigationOptions: {
      title: 'App'
    }
  }
  );

  export default createAppContainer(navigator);

  ```

To enable actions you'll need to install **react-native-context-menu-view**. Otherways it will fallback to ActionSheet on iOS, and **nothing** will be happened on android.


`<Chatty bubbleProps={{
  actions: {
    options: [
      {
       title: "Hello!"
       onPress: () => null
      }
    ]
  }
}}/>`
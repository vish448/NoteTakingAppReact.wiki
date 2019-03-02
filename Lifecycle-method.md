# Lifecycle Methods

Inbuilt lifecycle methods
## Constructor ()
 Help to set initial state of the component
## Render ()
 Than it renders that initial state with the use of that constructor 
**React Lifecycle methods loads after these.**
## ComponentDidMount ()
 After render methods done. It looks for these information and it mount the component.
Many things you can do with componentDidMount. for example making a an API call. Doing an Ajax request.
## ComponentDidUpdate ()
 It runs when ever your component state changes or when the component receives and update.
## ComponentWillMount ()
 This has been deprecated in version  16.4 and removed completely from version 17
## ComponentWillUnmount()
 Invokes whenever component is removed from the DOM. forexample. You user react router and change the route then it will call this method.
## static getDerivedStateFromProps() --new
 it derived the state of the component from the props you're receiving.

NOTE: You don't need to bind lifecycle methods as react do it for you.

 
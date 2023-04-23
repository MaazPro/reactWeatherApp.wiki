### Connection with Api in App.js

* Imports the useState react hook from react library.

* This hook allows to track state in the newly released function component by react.

* Imports axios an HTTP client for the browser which runs on the client side using XMLHttpRequests.

* The state below takes in 2 values date and .

* Data is the value passed to it.

* setData is the function that is used to change the state of the hook or the value of the hook.

* The state below takes in 2 values location and setLocation.

* location is the value passed to it.

* setLocation is the function that is used to change the state of the hook or the value of the hook.

* This hook will grab the location value passed to it by the input element.

* This constant is the url value that is used to fetch data from the api.

* String literals are used in-order to pass values to the url by variable value.

* The  function is binded to the ”enter” key event.

* axios is used to fetch data and promise is used to capture and display in this respect the data is displayed in console for testing purpose. Previously defined url is used to pass the value to axios.

* By resetting the location value to non it clears the input field./snippet

`import React, {useState} from 'react'
import axios from 'axios'
function App() {
  const [data, setData] = useState({})
  const [location, setLocation] = useState('')
  
  const url = `https://api.openweathermap.org/data/2.5/weather?q=${location}&units=metric&appid=a219b95eac21b3e02ace9179b96e8182`;
  const searchLocation = (event) => {
    if (event.key === 'Enter') {
      axios.get(url).then((response) => {
        setData(response.data)
        console.log(response.data)
      });
      setLocation('');
    }
  }`
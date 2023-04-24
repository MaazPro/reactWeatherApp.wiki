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

```javascript
1      import React, {useState} from 'react'
2      import axios from 'axios'
3      
4      function App() {
5      
6        const [data, setData] = useState({})
7        const [location, setLocation] = useState('')
8        
9        const url = `https://api.openweathermap.org/data/2.5/weather?q=${location}&units=metric&appid=a219b95eac21b3e02ace9179b96e8182`;
10     
11       const searchLocation = (event) => {
12         if (event.key === 'Enter') {
13           axios.get(url).then((response) => {
14             setData(response.data)
15             console.log(response.data)
16           });
17           setLocation('');
18         }
19       }
```

***

### Page Structure

* The div with the  of “app” is the root div of the page which hold all the elements used in this project.

* The div below with the  of “search” holds the input field element which is used to insert the data for the search query.

* The div with the  of “container” is wrapper div that holds the elements that are used to display data on the front end.

* The page is divided in to two portions top and bottom.

* The div with  of “top” hold the div that displays the location inserted by the user.

* The div with  of “temp” that displays the temperature from the Api.

* The div with  of “description” is the div that is rotated to 279 degrees which will display the description of the weather fetched from the Api.

* The div with  of “bottom” is the wrapper div which holds the elements that are displayed at the bottom of the page.

* The div with  of “feels” displays the feels like value which is fetched from the Api.

* It holds 1 child element “<p></p>” that will display the fetched value.

* The div with className of “humidity” displays the humidity value which will be fetched from the Api. - It holds 1 child element “<p></p>” that displays the fetched value.

* The div with className of “wind” that displays the wind speed value which will be fetched from the Api. - It holds 1 child element “<p></p>” that displays the fetched value.

![image](https://user-images.githubusercontent.com/32775876/233869128-614d9903-6eb4-4727-9743-d28a86937a1d.png)

![image](https://user-images.githubusercontent.com/32775876/233869223-25205907-5f5d-481b-9f3c-3d5a030012cb.png)

![image](https://user-images.githubusercontent.com/32775876/233869246-0b5ccbaa-30cb-465e-aa6e-34e367f050cd.png)

***

### Displaying data in App.js

* Fetches name property from captured response in the data object.

* Fetches temp property from captured response in the data object. The value is rounded and displayed as a whole number.

* The if statement that checks if the main proper existed in the data object. If it exists it displays the value if it doesn’t it displays null.

* The expression checks if the name property is defined which is fetched from the input field. It removes the bottom container div from the page when it refreshes.

* {data.main ? <p [[sym-text:className='bold'>{data.main.feels_like.toFixed()}°C</p>(Z1904sL)]] : null} The jsx expression checks if the main feels like property exists, it then displays a whole number or integer values otherwise it displays null.

* {data.main ? <p  : null} The jsx expression checks if the humidity property exists, it then displays the value otherwise it displays null.

* {data.wind ? <p  KM/H</p> : null} The jsx expression checks if the main wind speed property exists, it then displays a whole number or integer values otherwise it displays null.

![image](https://user-images.githubusercontent.com/32775876/233869875-db9f0ea4-6a4d-44cf-a110-4e839665e664.png)

![image](https://user-images.githubusercontent.com/32775876/233869887-51f136d2-5bed-4dd3-af4a-f6083fadebb3.png)




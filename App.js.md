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

```javascript
20       return (
21         <div className="app">
22           <div className="search">
23           <input
24               value={location}
25               onChange={event => setLocation(event.target.value)}
26               onKeyPress={searchLocation}
27               placeholder='Enter Location'
28               type="text" />
29           </div>
30          <div className='container'>
31           
32           <div className='top'>
33             <div className='location'>
34               <p>{data.name}</p>
35             </div>
36             <div className='temp'>
37               {data.main ? <h1>{data.main.temp.toFixed()}°C</h1> : null}
38             </div>
39             <div className='description' >
40             {data.weather ? <p>{data.weather[0].main}</p> : null}
41             </div>
42           </div>
43           {data.name != undefined && 
44                 <div className= 'bottom'>
45                 <div className='feels'>
46                 {data.main ? <p className='bold'>{data.main.feels_like.toFixed()}°C</p> : null}
47                   <p>Feels like</p>
48                 </div>
49                 <div className='humidity'>
50                 {data.main ? <p className='bold'>{data.main.humidity}%</p> : null}
51                   <p>Humidty</p>
52                 </div>
53                 <div className='wind'>
54                 {data.wind ? <p className='bold'>{data.wind.speed.toFixed()} KM/H</p> : null}
55                 <p>Wind Speed</p>
56                 </div>
57               </div>
58           }
59          </div>
60         </div>
61       );
62     }
63     
64     export default App;
```

***

### Displaying data in App.js

* Fetches name property from captured response in the data object.

* Fetches temp property from captured response in the data object. The value is rounded and displayed as a whole number.

* The if statement that checks if the main proper existed in the data object. If it exists it displays the value if it doesn’t it displays null.

* The expression checks if the name property is defined which is fetched from the input field. It removes the bottom container div from the page when it refreshes.

* {data.main ? <p [[sym-text:className='bold'>{data.main.feels_like.toFixed()}°C</p>(Z1904sL)]] : null} The jsx expression checks if the main feels like property exists, it then displays a whole number or integer values otherwise it displays null.

* {data.main ? <p  : null} The jsx expression checks if the humidity property exists, it then displays the value otherwise it displays null.

* {data.wind ? <p  KM/H</p> : null} The jsx expression checks if the main wind speed property exists, it then displays a whole number or integer values otherwise it displays null.

```javascript
30          <div className='container'>
31           
32           <div className='top'>
33             <div className='location'>
34               <p>{data.name}</p>
35             </div>
36             <div className='temp'>
37               {data.main ? <h1>{data.main.temp.toFixed()}°C</h1> : null}
38             </div>
39             <div className='description' >
40             {data.weather ? <p>{data.weather[0].main}</p> : null}
41             </div>
42           </div>
43           {data.name != undefined && 
44                 <div className= 'bottom'>
45                 <div className='feels'>
46                 {data.main ? <p className='bold'>{data.main.feels_like.toFixed()}°C</p> : null}
47                   <p>Feels like</p>
48                 </div>
49                 <div className='humidity'>
50                 {data.main ? <p className='bold'>{data.main.humidity}%</p> : null}
51                   <p>Humidty</p>
52                 </div>
53                 <div className='wind'>
54                 {data.wind ? <p className='bold'>{data.wind.speed.toFixed()} KM/H</p> : null}
55                 <p>Wind Speed</p>
56                 </div>
57               </div>
58           }
59          </div>
60         </div>
61       );
62     }
```




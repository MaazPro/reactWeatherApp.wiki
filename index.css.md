### CSS file

* Imports google font.

```css
1      @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@100;200;300;400;500;600;700&family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');
2      
```

***

* Sets the default css property values.

```css
3      * {
4        box-sizing: border-box;
5        margin: 0;
6        padding: 0;
7      }
```

***

* Default properties.

```css
9      body {
10       font-family: 'Outfit', 'Segoe UI', 'Roboto', 'Oxygen',
11         'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
12         sans-serif;
13       -webkit-font-smoothing: antialiased;
14       -moz-osx-font-smoothing: grayscale;
15     }
16     
```

***

* Paragraph tag font size.

```css
17     p {
18       font-size: 1.6rem;
19     }
20     
```

***

* H1 tag font size.

```css
21     h1 {
22       font-size: 6rem;
23     }
```

***

* The root div that holds all the elements.

### 📄 src/index.css
```css
25     .app {
26       width: 100%;
27       height: 100vh;
28       position: relative;
29       background-color: rgba(0,0,0,0.4);
30       color: #fff;
31     }
32     
```

***

* This adds a background image to the page and allows it to move according to the size of the screen.

![image](https://user-images.githubusercontent.com/32775876/233870176-7092385f-fe6c-4731-a41c-6668a93be87a.png)
***

* This targets the search input field and places it in the center of the page with a little of padding “1rem”.

![image](https://user-images.githubusercontent.com/32775876/233870198-c4fecc55-25ce-41bc-9966-6327b29ca48e.png)

***

* This targets the input field’s appearance.

* padding: .7rem  Top and bottom padding of 7rem and left and right padding of 1.5rem.

* 1.2rem; Font size of the value the input field holds.

* 25px; This curves the left and right border of the input field by 25%.

* border: 1px solid  0.8); and background:  0.1); This places a thin border of 1px and changes its color to the rgba value stated figures.

* color: #f8f8f8; Font color of input field.

![image](https://user-images.githubusercontent.com/32775876/233870271-ce3c988c-b03e-4d62-a402-3d67ff59787f.png)

***

* This sudo class targets the color of the place holder of the input field.

![image](https://user-images.githubusercontent.com/32775876/233870294-3898b02c-7692-486b-8d10-f1490e797377.png)

***

* This adds the width span size of the page to the top container. It also adds a 1rem margin to the top and bottom of the container and adds auto width to right and left of the container (div).

![image](https://user-images.githubusercontent.com/32775876/233870309-04ea0e28-bde8-44c7-8dc9-06bd4602eabf.png)

***

* This targets the wrapper div of all the elements and makes the page mobile responsive.

* 700px; This places a maximum width value constraint on the container div and helps provide the mobile responsive feel to the elements and content on in the div.

* height: 490px; height value of the container.

* margin: auto; margin is the size between elements which is set to auto.

* padding: 0 1rem; Padding of elements on the left and right.

* position: relative; This allows to move the elements on the page.

* top: 10%; Adds spacing from the top of the page.

* column; Adds responsiveness to the page and arranges the elements and content in 1 column when on a smaller screen (Device).

*  space-between; This places horizontal spacing between the elements.

![image](https://user-images.githubusercontent.com/32775876/233870365-28741bd9-ab6c-4609-b487-3a036d0474a7.png)

***

* position: relative; The relative property allows to position the div at different positions on the page.

* right: -90%; Moves the description div to the right of the page.

* 0 0; The property value pair below allows to change position of the element.

* transform:  This rotates the element.

![image](https://user-images.githubusercontent.com/32775876/233870403-1f446fac-f8a9-4db1-8027-6a01feaeda72.png)

***

* display: flex; The property value pair below allows the use the flex-direction property value pair.

* justify-content:  The property value below adds responsiveness to the page and places even spaces between the elements and content. Therefore when the screen size changes the content maintain uniform space between them. This provides a better responsive feel to the page.

* center; This aligns the text in the div in the center.

* width: 100%; This gives a 100% width to the bottom container.

* margin: 1rem auto; Padding of the element at the top and bottom of the page. The padding on the right and left is set to auto which aligns the container in the center.

* padding: 1rem; Padding of 1rem at the top, right, bottom and left of the container.

* 12px; Rounds the four edges of the div by 12px.

* background-color:  0.2); This adds a background color to the give which gives it its light silver appearance.

![image](https://user-images.githubusercontent.com/32775876/233870456-cf597ed8-bae8-4bcb-a4a5-09cbee5557b3.png)

***

* Every element with a class name of “hold” will be bold or have a darker and bigger appearance.

![image](https://user-images.githubusercontent.com/32775876/233870477-8f7a42da-15fe-4846-84e6-59dff0d572e1.png)

***











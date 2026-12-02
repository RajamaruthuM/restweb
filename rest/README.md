# Ex.05 Complex Problem: Restaurant Website
## Date:30.11.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html

<html>
    <head>
        <title>Feel The Food</title>
        <link rel="stylesheet" href="homr.css">
    </head>
        <body>
            <h1 >FEEL THE FOOD</h1>
            <div class="lk" >
                <a href="home.html">Home</a>
                <a href="menu.html">Menu</a>
                <a href="admin.html">Admin</a>
                <a href="contact.html">contact</a>
            </div>
            
            <div class="lks">
                <img src="Feel-The-Food-2-Modern.jpg"> 
                <img src="Feel-The-Food-1.jpg" > 
            </div> 
            <footer>
                &copy; Rajamaruthu M (26014342)
            </footer>    
        </body>
</html>


homr.css

.lk
{
    display: flex;
    position: fixed;
    margin-top: 0%;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 100%;
    background-color:rgb(218, 148, 63) ;
    border-style: 30PX solid;
    top:0;

}
a
{
    color: black;
}
body
{
    background-image:url(Blur-Background-Laptop.jpg);
}
.lks
{
    display: flex;
    justify-content: space-around;
    gap: 200px;
    width: 100%;
    height: 80%;
}

.lks img
{
    display: flex;
    flex-direction: row;
    border-radius: 20px;
    border: 20px solid black;
  

}
h1
{
    margin-top: 20px;
    text-align: center;
    color: whitesmoke;
    font-weight: 300;
}
footer
{
    display: flex;
    background-color: black;
    color: whitesmoke;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    font-size: larger;
    bottom: 0;
}


menu.html


<html>
    <head>
        <title>Menu</title>
        <link rel="stylesheet" href="rest.css">
    </head>
    <body>
        <h1>MENU</h1>
        <div class="menu">
            <div class="lk" >
                <a href="home.html">Home</a>
                <a href="menu.html">Menu</a>
                <a href="admin.html">Admin</a>
                <a href="contact.html">contact</a>
        </div>
            <div class="menuitems">
                <img src="chickenburger.jpg">
                <h3>Chicken Burger</h3>
                <p> RS.70 </p>
            </div>

            <div class="menuitems">
               <img src="chickensandwich.jpg">
               <h3>Chicken Sandwich</h3>
               <p>RS.90</p>
            </div>

            <div class="menuitems">
                <img src="crispychicken.jpg">
                <h3>Crispy Chicken</h3>
                <p>RS.80</p>
            </div>

            <div class="menuitems">
                <img src="chickenmomos.jpg">
                <h3>Chicken Momos</h3>
                <p>RS.60</p>
            </div>

            <div class="menuitems">
                <img src="chickentandoori.jpg">
                <h3>Chicken Tandoori</h3>
                <p>RS.120</p>
            </div>

            <div class="menuitems">
                <img src="chickentikka.jpg">
                <h3>Chicken Tikka</h3>
                <p>RS.100</p>
            </div>

        </div>
        <footer>
                &copy; Rajamaruthu M (26014342)
        </footer>
    </body>

rest.css


.lk
{
    display: flex;
    position: fixed;
    margin-top: 0%;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 100%;
    background-color:rgb(218, 148, 63) ;
    border-style: 30PX solid;
    top:0;
    color: black;
}
body
{
    background-image: url("FoodandRestaurants.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center;
}
h1
{
    text-align: center;
    font-weight: bold;
    background-color: bisque;
    font-style: oblique;
    letter-spacing: 2px;
    line-height: 2;
    border-radius: 20px;
}

.menu
{
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    align-items: center;
    margin-top: 200px;
    gap: 5px;
    
   
}
.menuitems
{
    background-color: beige;
    width: 150px;
    height: 300px;
    text-align: center;
    padding: 10px;
    border-radius: 20px;

}
.menuitems img
{
    width: 100%;
    height: 200;
    border-radius: 20px;

}
footer
{
    display: flex;
    background-color: black;
    color: whitesmoke;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    font-size: larger;
    bottom: 0;
}

admin.html

<html>
    <head>
        <title>Admin</title>
        <link rel="stylesheet" href="admin.css">

    </head>
    <body>
        <h1>ADMIN</h1>
        <div class="Admin">
             <div class="lk" >
                <a href="home.html">Home</a>
                <a href="menu.html">Menu</a>
                <a href="admin.html">Admin</a>
                <a href="contact.html">contact</a>
            </div>
            
            <div class="team">
                <img src="Rajamaruthu.jpeg">
                <h3>Rajamaruthu M</h3>
                <p>CEO</p>
            </div>
            <div class="team">
                <img src="hermione.jpeg">
                <h3>Hermione</h3>
                <p>Asst CEO</p>
            </div>
            <div class="team">
                <img src="tony.jpeg">
                <h3>Tony Stark</h3>
                <p>General Manager</p>
            </div>
            
            <div class="team">
                <img src="jhon.jpeg">
                <h3>Jhon Wick</h3>
                <p>Asst Manager</p>
            </div>
            
            <div class="team">
                <img src="harry.jpeg">
                <h3>Harry</h3>
                <p>Cashier</p>
            </div>

            <div class="team">
                <img src="ghost.jpeg">
                <h3>Ghost Rider</h3>
                <p>Executive Chef</p>
            </div>

            <div class="team">
                <img src="natasha.jpeg">
                <h3>Natasha Romanoff</h3>
                <p>Customer Service Manager</p>
            </div>
            
        </div>

        <footer>
                &copy; Rajamaruthu M (26014342)
        </footer>
    </body>



</html>

admin.css

.lk
{
    display: flex;
    position: fixed;
    margin-top: 0%;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 100%;
    background-color:rgb(218, 148, 63) ;
    border-style: 30PX solid;
    top:0;
    color: black;
}
body
{
    background-image: url("FoodandRestaurants.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center;
}
h1
{
    text-align: center;
    font-weight: bold;
    background-color: rgb(177, 148, 114);
    font-style: oblique;
    letter-spacing: 2px;
    line-height: 2;
    border-radius: 20px;
}

.admin
{
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    gap: 5px;
    margin-top: 200px;
    align-items: center;
}
.team
{
    background-color: rgb(177, 148, 114);
    width: 150px;
    height: 310px;
    text-align: center;
    padding: 10px;
    border-radius: 20px;

}
.team img
{
    width: 100%;
    height: 200;
    border-radius: 20px;

}
footer
{
    display: flex;
    background-color: black;
    color: whitesmoke;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    font-size: larger;
    bottom: 0;
}


contact.html

<html>
    <head>
        <title>Contact Us</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
        <h1>Contact Us</h1>
        <div class="lk" >
                <a href="home.html">Home</a>
                <a href="menu.html">Menu</a>
                <a href="admin.html">Admin</a>
                <a href="contact.html">contact</a>
        </div>
        <div class="an">
            <h2>Contact:</h1>
            <p>Mail: Tony@gmail.com</p>
            <p>Phone: 9898767624</p>
        </div>
        <div class="an">
            <h2> Address: </h2>
            <p>1600 Pennsylvania Avenue NW,</p>
            <p>Washington, D.C.,</p>
            <p>USA.</p>
        </div>
        <footer>
                &copy; Rajamaruthu M (26014342)
        </footer>
    </body>
</html>

contact.css

.lk
{
    display: flex;
    position: fixed;
    margin-top: 0%;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 100%;
    background-color:rgb(218, 148, 63) ;
    border-style: 30PX solid;
    top:0;
    color: black;
}
body
{
    background-image: url("FoodandRestaurants.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center;
}
h1
{
    text-align: center;
    font-weight: bold;
    background-color: bisque;
    font-style: oblique;
    letter-spacing: 2px;
    line-height: 2;
    border-radius: 20px;
}
h2
{
    margin-top: 30px;
    font-weight: 100px;
    font-style: oblique;
    letter-spacing: 2px;
    line-height: 2;
}
.an
{
    background-color: antiquewhite;
    width: 15%;
    border-radius: 20px;
    padding: 10px;
    margin-top: 10px;
}
p
{
    margin-left: 40px;
}
footer
{
    display: flex;
    background-color: black;
    color: whitesmoke;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    font-size: larger;
    bottom: 0;
}

```
## OUTPUT:
```
![alt text](<../Screenshot 2026-12-02 190902.png>)
![alt text](<../Screenshot 2026-12-02 190916.png>)
![alt text](<../Screenshot 2026-12-02 190934.png>)
![alt text](<../Screenshot 2026-12-02 191009.png>)
```
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.

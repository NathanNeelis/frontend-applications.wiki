### Would I use React again?
I think I will, at the start of learning react I got a bit overwhelmed by the new way of working.  
But working in components really is a big plus and I like the fact of the big community behind it.  
Also, I already found some useful NPM packages for React, that just make my life easier.  

### Intro
So as you already read above, I do like working in React and I do see its values. But.. `there is always a but`  
I haven't seen much of other frameworks just yet, so to build a decent opinion I would need to work with some other frameworks first.  
During our course, I attended a debate with other students working with other frameworks like Vue and Svelte to find out which was the best.  I don't think there is a simple answer to which framework is the best, I think each one suits your needs depending on the project as well. But in this wiki page I would like to take React under the loop. I will describe some advantages and disadvantages as I experienced working with React the last two weeks. 


***

### Advantages
#### Components
The use of components is really helpful in creating websites. I learned how to create component-based designs and found out how easy it actually is to re-use components without having to rewrite each part again with just different content.
  
By using components it is also less likely to get errors along the way, once a component works, it should work the other times just as well when you re-use it. 

#### Hooks vs classes
I started off with learning classes, but as it was almost a requirement to use Hooks in my course I had to learn all about Hooks right after I just thought I understand how everything worked. I actually liked working with classes, it gave me a sense of structure, which got taken away when using Hooks again. But after working a while now with Hooks I see how the Hooks make writing the components easier than with classes. The use of state is simplified and also the binding of `.this` is erased. 

#### Documentation
So during the debate, I heard other students that found the React documentation hard to understand, not complete, or just not sufficient. I on the other hand found the documentation very clear. I took some time reading through it and together with some exercises on FreeCodeCamp I learned the basics of React rather quickly. 

#### Create-React-App
This is a boilerplate that sets up almost everything you need to get started. It has a bundler that when you build your app it creates browser readable files. It works in Node and has preset scripts in the package.json to start and build the application. There are also additional NPM packages for example routing and deploying packages.

***
### Disadvantages

#### Documentation
Wait.. wasn't this also in the advantages? Yes, you're right. But I also had something to complain about the documentation. You start off by learning React with classes, and once you're through all of that, you start learning the Hooks that replace the classes. This wasn't confusing, and it might even be the right way to learn about lifecycles and states, but it took me yet again some time to really understand the Hooks, which felt like learning something all over again and I already was short on time. So why couldn't I learn about the implementation of Hooks from the start?

#### JSX
It's not that I do not like JSX or find it difficult to write. But I do think it's chaotic. In my learning phase, my code files got really cluttered with JSX that contained HTML syntax and had javascript variables through them and even functions and the like. It takes some getting used to, but I do think there are better alternatives in other frameworks that use a cleaner and more structured approach.  
Below is a somewhat big example to show how cluttered it can get. 
```javascript
    return (
        <div>
            <SubTitle title="De statistieken over de Park & Ride faciliteiten" />
            <article className="PRStatistics">

                <CountToTarget count={arrayLength(props.allData)} title="Alle faciliteiten" /> 
                <CountToTarget count={countParkingSpots(props.allData)} title="Alle parkeerplaatsen" /> 
                {/* ANOTHER COUNT  */}
                <div className="countContainer">
                    <div className='counter' style={ counterValue }>
                        <CountUp end={ amount.length } duration={5}/>
                        </div>
                    <div className='cityInputContainer'>
                        <input id="cityInput" placeholder='Search for a city' />
                        <button id="submitBtn" type="button" onClick={getCityName}>
                            enter city
                        </button>
                    </div>
                </div>
            </article>
                {myCity && <article>
                <div className="infoBlock">
                    <div>
                        <h2> {myCity}</h2>
                        {parkingSpots && <p>
                            <span>{myCity}</span> heeft <span>{amount.length}</span> Park en Ride faciliteiten 
                            dat een totaal heeft van <span>{parkingSpots}</span> parkeerplaatsen.
                        </p> }
                    </div>
                <CityImage />
                </div>
            </article> }
        </div>
    );
```

#### CSS Styling
In React you can also create object variables that contain styling elements. But the difference from normal CSS styling React uses camelCase notation instead of normal CSS syntax. So for example `background-color: white;` should be `backgroundColor: "white",` in react. But when using the Create-React-App boilerplate you also have an original css stying sheet. So later in my project, I found out that I was styling in my styling sheet as well as in individual components using React Styling. At that point, styling gets really messy, and that really is a disadvantage. The next time when I use react, I will try to do my styling in one or the other. Not in Both.  
The example below is a styling object variable in React
```javascript
let counterValue = {
    height: "10vw",
    width: "10vw",
    backgroundColor: "#00bfbf",
    borderRadius: "50%",
    textAlign: "center",
    display: "flex",
    alignItems: "center",
    justifyContent: "center",
    fontSize: "2em",
    fontFamily: "'Thasadith', sans-serif",
    fontWeight: "700",
    color: "white",
    marginBottom: ".5em"
}
```
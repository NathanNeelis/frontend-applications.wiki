### Starting with react
Since I had zero experience with frameworks, React felt like it was super complicated having looked at some code examples, hard to understand. But this course might be the final push I needed to dive in. So I started with the documentation. I read a lot about how components work and how you can use a lifecycle method. After reading I started off with some tutorial exercises on FreeCodeCamp.org. This helped me to get started and learned me a great deal. However, these exercises use classes instead of Hooks. So when I thought I got the gist of it, I had to switch to Hooks. This took some more time to get used to.

### Content
>[Components](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#Components)  
[Hooks](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#Hooks)  
[State](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#State)  
[Local Storage](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#local-storage)  
[Deploying](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#Deploy)  
[D3 in React](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#D3-in-React)  
[Routing in React](https://github.com/NathanNeelis/frontend-applications/wiki/Using-react#routing-in-react)  

### Components
Components are small blocks of code that you can re-use to render a website. 
Take for example my Call To Action component.
```javascript
function CTA (props){
    return (
        <div >
        <a href={props.target} className="ctaStyle" >
            {props.content}
        </a>
        </div> 
    );
  }

  export default CTA

```
This component renders a div with a link that takes props.target as a href attribute. and props.content as its text attribute. 
This means that I now can use this component to render a Call To Action button. As you can see in my App component, I re-use this component several times.

```javascript
return (
     ...
        <section>
          ...
          <CTA target="#statistics" content="Bekijk jouw stad!"/>
        </section>

        {allData && <section id="statistics" >
          ...
          <CTA target="#d3BarChart" content="P+R in de Randstad"/>
        </section> }

        {allData && <section id="d3BarChart">
          ...
          <CTA target="#endConclusion" content="Lees de conclusie"/>
        </section> }

        <section id="endConclusion">
          ...
        </section>

        <section className="footer">
          ...
        </section>
     ...
}

```

As I started writing components, I still used classes.  
The example below is a simple counter that is a class.  
```javascript
export default class Counter extends React.Component {
    constructor(props) {
      super(props);
      this.state = {
        count: 0
      };

      this.increment = this.increment.bind(this)
      this.decrement = this.decrement.bind(this)
      this.reset = this.reset.bind(this)

    }

    increment(){
      this.setState(state => ({
        count: state.count + 1
      }));
    }
  
    decrement(){
      this.setState(state => ({
        count: state.count - 1
      }));
    }
  
    reset(){
      this.setState( () => ({
        count: 0
      }));
    }
  

    render() {
      return (
        <div>
          <button className='inc' onClick={this.increment}>Increment!</button>
          <button className='dec' onClick={this.decrement}>Decrement!</button>
          <button className='reset' onClick={this.reset}>Reset</button>
          <h1>Current Count: {this.state.count}</h1>
        </div>
      );
    }
  };
```
When you use state in classes you have to bind 'this', to update the values. Using hooks this code is much shorter and easier to write once you understand how the hooks work.  

### Hooks
So Hooks replace the class components. There are a few rules to use hooks:  
> Only call hooks at the top level and don’t call Hooks inside loops, conditions, or nested functions.  

Back to the count component shown earlier in classes. Below here is the same result but then using Hooks. 
```javascript
export default function CounterHook () {
    const [count, setCount] = useState(0)
  
    return (
        <div>
          <button className='inc' onClick={() => setCount(count + 1)}>Increment!</button>
          <button className='dec' onClick={() => setCount(count - 1)}>Decrement!</button>
          <button className='reset' onClick={() => setCount(0)}>Reset</button>
          <h1>Current Count: {count}</h1>
        </div>
      );
}
```
As you can see, using hooks is very clean and short. It is also better to read once you understand how the state works in Hooks.


### State
In state you have a useState and a setState.  
useState is the initial state, it is often set to `0` or `null`. 
the setState is the state that updates the useState on changes and rerenders that component.  
I used state on different occasions but in the example below I use it to fetch my data.
```javascript
export default function App () {
const [allData, setAllData] = useState(null);

useEffect (() => {
  async function fetchData() {
    const endpointNPR = 'url';
    const response = await fetch(endpointNPR);
    const data = await response.json();

    setAllData(data);
  }
  fetchData()
  

}, []);

  return ();

```
As you can see in the example, the useState is null, but in the useEffect it updates the `allData` with new data which now returns my data.
The `useEffect hook` updates the changed components. Pre hooks they where called `ComponentDidMount` and `ComponentWillUnmount` but now it is combined. 

So if I would `console.log(data)` before the useEffect hook it will return `null` but if I would log it after the useEffect hook it will return my data.

### Local storage
I had a bit of a struggle with the local storage in React. Laurens had shown us an example using plain javascript which I had some trouble getting to work in React. 
Storing the variable in the local storage was easy, I did it by using an input value as shown in the example below:
```javascript

    useEffect (() => {
        let storageValue = localStorage.getItem('city')
        setCity(storageValue)
        let cityName = document.getElementById('cityInput')
        cityName.value = city
        
    }, [city]);

    function getCityName(){
        let cityName = document.getElementById('cityInput').value
        let cityNameClean = cityName.charAt(0).toUpperCase() + cityName.slice(1)
        storage.setItem('city', cityName)
        // UPDATE COUNT VALUE
        setMyCity(cityNameClean)
    }
    return (
      <div className='cityInputContainer'>
        <input id="cityInput" placeholder='Search for a city' />
        <button id="submitBtn" type="button" onClick={getCityName}>
         enter city
        </button>
      </div>
```
When I click on the button it fires the function getCityName. This stores the input value under `city` in the local storage. It also updates the state of `myCity` with the value of the input. But I also want the value in my input field whenever I have refreshed the page. So in the useEffect I replace the value of the input with the city name stored in the local storage.

### Deploy
I deployed my react app on github pages. I was struggling with this until I got a [resource from Rick Groot](https://dzone.com/articles/how-to-deploy-react-apps-for-free-with-github-page) And I noticed I was nearly there. As I followed the steps I got my webpage running on Github pages by using the [NPM package GH pages](https://www.npmjs.com/package/gh-pages). Worth noting is that if you have already turned on your Github pages manually, you might to set it to the newly created branch.  

### D3 in React
There are various ways to implement D3 in the react framework. For example, you can integrate D3 in a way that React handles everything, including the update of the visual. And there is also the approach that you let D3 handle as much as it possibly can without React interfering. I choose the latter, I embedded my D3 in a component but removed the fetching of the data. I let React handle the data fetching and sending it to the D3 visual by using props. See my code below:  
#### Data fetching 
```javascript
    const [allData, setAllData] = useState(null);

    useEffect (() => {
    async function fetchData() {
        const endpointNPR = 'https://gist.githubusercontent.com/NathanNeelis/b28e16c0433b12da6bc716b276901ae9/raw/402754fa45924af802d06c5672043153bb990d5b/NPR_park_and_ride';
        const response = await fetch(endpointNPR);
        const data = await response.json();

        setAllData(data);
    }
    fetchData()
```
#### D3 visual component with sending data as props while passing it a transforming function
The D3 visual is called `MakeVisualization`
```javascript
return (
    {allData && <section id="d3BarChart">
      <SubTitle title="Hoe goed facaliteren de randstad steden de Park & Rides mogelijkheden?"/>
      <Intro content={introD3}/>
      <MakeVisualization data={cleaningData(allData)}/>
      <CTA target="#endConclusion" content="Lees de conclusie"/>
    </section> }
);
```
#### D3 embedding in React
In this code example I create a useRef for the svg component which I send as arguments together with the data in a function that creates the barchart. This function is set in the lifecycle method `useEffect` so it handles changes.
```javascript
export default function MakeVisualization(props) {
    const svgRef = useRef();

    useEffect(() => {
        CreateChart(props.data, svgRef)      
    }, );

    return (
        <div>
            <div className="container">
                <div className="group">
                    <input type="checkbox" id="xd" />
                    <label htmlFor="xd">Click here to compare total P+R parking spaces for each Randstad city</label>
                </div>
            </div>
            <div className="mainContainer">
                <svg ref={svgRef}  style={ SvgStyle }></svg>
            </div>
        </div>
    );
}
```

### Routing in React
Routing was not really necessary for my porject but I did want to learn how this worked for future projects.  
So on my webpage, I created a simple about route with a page that informs the reader about me and links to my Github and Linkedin.  
But how does routing work in React? Well, it's fairly easy actually since there is a package for it!  
Its called React Router. After installing you have to import some functions to get it working but there is very good [documentation](https://reactrouter.com/web/guides/quick-start) on it. Your whole app goes into the router. Here you can create a navigation that doesn't have to be reloaded on page switches. In the router below the navigation, you create a `switch` with `links` to new pages.  
Below here is an example of how I implemented routing in React
```javascript
import { BrowserRouter as Router, Switch, Route } from "react-router-dom";

export default function App () {

  return (
    <Router>
     <div className="App" style={ AppStyle }>
      <Navigation />
        <Switch>
          <Route exact path="/frontend-applications">
            <Home />
          </Route>
          <Route path="/frontend-applications/about">
            <About />
          </Route>
        </Switch>
      </div>
    </Router>
  )
}
```
The `<Home />` function contains all react components that I use for the homepage. The `<About />` function contains all the content for my about page. Above that, there is a `<Navigation />` function that doesn't switch when the user goes to a different page.
  
The navigation looks like this:
```javascript
import { Link } from "react-router-dom";

export default function Navigation(){
    return (
    <div className="navigation">
        <ul>
            <li>
                <Link to="/frontend-applications">Home</Link>
            </li>
            <li>
                <Link to="/frontend-applications/about">About</Link>
            </li>
        </ul>
    </div>
    );
}
```
The reason for the `/frontend-applications` link is because I had to deploy it on Github Pages, and if I don't set it to this value, it removes the rest of the URL. So my Github page will be `https://nathanneelis.github.io/` and that only shows the menu.  
  
Below a gif to visualize the routing.
![routing](https://user-images.githubusercontent.com/55492381/100386996-32425d80-3027-11eb-8db7-5aa83aaff48f.gif)
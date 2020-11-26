### Starting with react
Since I had zero experience with frameworks, React felt like it was super complicated having looked at some code examples, hard to understand. But this course might be the final push I needed to dive in. So I started with the documentation. I read a lot about how components work and how you can use a lifecycle method. After reading I started off with some tutorial exercises on FreeCodeCamp.org. This helped me to get started and learned me a great deal. However, these exercises use classes instead of Hooks. So when I thought I got the gist of it, I had to switch to Hooks. This took some more time to get used to.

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

### Hooks

### Lifecycle

### Local storage

### Deploy
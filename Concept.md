### Intro
The cities become busier and busier every year. In the centrum areas of the cities is hardly room for cars from every visitor. This is the reason most city centers can be reached with public transport. But public transport can be very expensive if you travel with multiple persons, especially for long distances. But parking your car near the city center can be very expensive as well. The solution for this is the P+R parking areas. Often there is a special offer when you park your car in a P+R and travel the last bit into the city center with public transport. This saves you a high parking bill and the time of searching for a viable parking spot near the city.  

But there is another group, these are the people that want to travel by train, but cannot park their car at the train station. Take for example Amsterdam Central station, it's nearly impossible to park your car near and if you are able to find a parking garage, you probably pay a high amount. The P+R parking areas are also a solution for this group, park your car for a reasonable or sometimes even free, depending on what city, and travel to the train station with other public transport.  

### Research questions
**Main research question: Which city uses the Park and Ride parking areas the best to keep cars from their city center?**   
**Sub question 1:** Which Randstad cities facilitates the Park and Ride concept the best?  
**Sub question 2:** How many facilities are there?  
**Sub question 3:** What is the capicity?  
**Sub question 4:** How much do our major cities (Randstad) use Park & Ride falicities?

### Which data do I need?
[NPR open dataset: parking data v2](https://npropendata.rdw.nl/parkingdata/v2/)  
This dataset is a pack of URL's to specific datasets about each parking area.  
I filtered this dataset on all parking areas that had "P+R" in their name.  
These were 405 results from which I fetched the data and saved it into a [Github Gist](https://gist.githubusercontent.com/NathanNeelis/b28e16c0433b12da6bc716b276901ae9/raw/402754fa45924af802d06c5672043153bb990d5b/NPR_park_and_ride).  
The interesting variables in these specific datasets are:  
* Description - _Name of the parking area_    
* Accespoint address city - _city of the parking area_  
* Operator name - _Also name of the city, in case the accespoint data is invalid_  
* Specifications capacity - _Amount of parking spaces_  
* Rates - _there is information about the rates of the facilities, but it's hard to get_


### Ideas and concepts
##### Intro
So I wanted to tell a story. I start my concept with an intro of what the issue is. In my case this is keeping the car outside of the city because cities get too crowded. There is hardly any parking possibilities left in the innercity and the ones that are available are very expensive. But there is a solution. And this is the second part of the intro of my concept. The solution is Park & Ride facilities. 
 
##### Insight in Park & Ride
After the intro, I want to start giving insights into the Park & Ride facilities. How many are there in The Netherlands? How much capacity is there for cars? And what about an individual city? Since there are so many cities in The Netherlands and not all of them are interesting, I want to give users control to search for their interests. This will give an information block on the Park & Ride facilities and their capacity for each entered city.  

##### Dive into details 
The third part of the webpage will dive into details of the Randstad cities with a bar chart which shows all the Park & Ride facilities in the Randstad and their capacity. Using the filter option, you add up all capacities for each Randstad city showing a total value for each city.  
  
##### Conclusion
At last, I will give a conclusion of my insights. It's not that one is better than another. But there is probably one city that uses the Park & Ride facilities a lot and a city that uses it less for whatever reason. Reasons could be tourism or not having issues with cars in the city.
  
Below here an example of my concept. The pink lines are viewports.  
![concept](https://user-images.githubusercontent.com/55492381/100363774-7e78a800-2ffd-11eb-8a76-0c75c0731b03.png)
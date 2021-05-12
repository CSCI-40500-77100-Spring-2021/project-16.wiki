###  **Microservice:** Events
The events microservice hosted on AWS and implemented using serverless AWS Lambda functions.
It consists of REST API (API Gateway), several serverless functions(AWS Lambda), and a database(DynamoDB).<br/>
![](https://cdn.discordapp.com/attachments/805944777954164757/841445825811841054/budokai.jpg)
**Description of Microservice:** <br/>
Lambda functions manage their own data so it's self-contained. users can add new events and can see one or all of the events.<br/>
The microservice is independently deployable, we used a serverless framework as a deployment tool. And if we need to redeploy this microservice it won’t affect other microservices. The microservice is implementation-independent as well. We used Node JS but if decide to use a different language for another microservice it won't affect others<br/>
Our microservice works asynchronously each function works separately and the execution of one function doesn't wait until another function finish. You can trigger 2 functions at the same time, the microservice will process it all<br/> 
<br>
**How the service should be called** <br/>
The service calls from our application using HTTP requests: POST and GET. Below is a description and requirements of microservice HTTP requests:<br>

**Create event**, calls on "add new event" form submission <br>
method: POST <br>
request endpoint: `budokai.karmazin.me/events/create_event` <br>
payload structure:
``` js
{
  "game":"Smash",
  "hostName":"Game Store",
  "eventDate":"06-04-2021",
  "price":"$10",
  "time": "10 PM",
  "address":"695 Park Ave, New York, NY 10065",
  "registration":"follow registration steps on our website",
  "description":"Super Smash Bros. Ultimate is a crossover fighting video game for the Nintendo Switch",
  "stream":"https://www.twitch.tv/",
  "type":"Online",
  "likes": "0",
  "prize": "$100"
}
```

**Get event by ID**, calls to display a specific event<br>
method: GET <br>
request endpoint + parameter: `budokai.karmazin.me/events/get_event?id=EVENT_ID`<br>
response will consist of event information: game, hostName, eventDate, price, time, address, registration, description, stream, type, likes, prize.

**Get events**, calls to display all events <br>
method: GET <br>
request endpoint: `budokai.karmazin.me/events/get_events`<br>
*parameters are not required <br>
response will consist of all events with corresponding information
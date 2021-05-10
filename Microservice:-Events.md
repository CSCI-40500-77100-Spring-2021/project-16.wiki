###  **Microservice:** Events
the Events microservice hosted on AWS and implemented using serverless AWS Lambda functions.
It consists of REST API (API Gateway), several serverless functions(AWS Lambda), and database(DynamoDB).<br/>
![](https://cdn.discordapp.com/attachments/805944777954164757/841445825811841054/budokai.jpg)
Description of Microservice: <br/>
They manage there own data so its self-contained, users can add new events and can see one or all of the events.<br/>
The microservice is independently deployable if ,you need more versions of this microservice you can do that<br/>
This services messages each other asynchronously each function works separately and you can call the event at the same time<br/>
the microservice will process it all<br/> 

##Create event <br>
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

##Get 1 event by ID<br>
method: GET <br>
request endpoint + parameter: `budokai.karmazin.me/events/get_event?id=EVENT_ID`

##Get events <br>
method: GET <br>
request endpoint: `budokai.karmazin.me/events/get_events`
*parameters are not required
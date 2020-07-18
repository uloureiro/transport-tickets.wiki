The main concept behind the inner workings of the application is not much different from most modern web applications. It is composed of the following elements:

- A Node/Express server for the backend
- A database server to store transactional data from customers and purchases
  - For that purpose **PostgreSQL** is an excellent fit since it is open source and most PaaS providers support it seamlessly
- An HTTP server to serve the Vue.js application
  - No much requirements on which option to go, so the decision will be taken based on the PaaS provider chosen
- The Vue.js application itself running on the customer's browser
- A 3rd party payment processing firm service to handle the credit card payment transactions (like PayPal, Giropay, Klarna, etc)
- A route calculator service capable to provide all possible public transportation routes between two different geolocations
  - [Routes](https://cloud.google.com/maps-platform/routes) from Google's Map Platform is the first option to go based on its cost-effectiveness and its well-known quality of service

The diagram below outlines how all those elements would be organized and also how they would communicate with each other.

<img src='https://github.com/uloureiro/transport-tickets/blob/master/docs/img/architecture.png' width='700' />


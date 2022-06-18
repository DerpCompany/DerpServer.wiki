Architecture

![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/695667/174452302-5f60a639-5b4a-4d0a-9d2a-253e983088b5.svg)

## Controller Layer

The controller layer's responsibility is to receive messages from external sources and to respond with messages that are optimal for the respective usage. The controllers are meant to be very thin classes with no business logic. 

A controller will defer any business logic to the service layer.

### HTML Controller

A HTML controller will interface with a Service and use it's result to populate a HTML template. The return value will be the name of the template to display.

#### HTML Page

An HTML will be delivered using a Mustache template and a payload to populate the content.

### API Controller

The API Controller will interface with a service to perform operations or retrieve data. The controller will send and receive Response objects that are automatically serialized from and to JSON. In this layer, we will need to map between the Domain object and the Response object.

## Service Layer

This layer will contain most of the business logic. This lawyer will operate only with Domain models. 

## Repository Layer

The Repository layer responsibility is to store and retrieve objects from a database. Repositories are intended to be very light classes who only access the database and interfaces Domain models and Entity models.

# Data models

## JSON Response

The Response objects are serializable into JSON via Jackson. This object is created from a Domain class and it is returned from the API Controller.

## Domain

Domain models will contain the information to perform the required business logic internal to the application. 

## Entity

Entity models are classes optimized for being stored in the database.
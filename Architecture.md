Architecture

![Untitled Diagram](https://user-images.githubusercontent.com/695667/174451741-418d6674-fa47-4d08-a0b3-f07aa9e9397b.jpg)

## Controller Layer

The controller layer's responsibility is to receive messages from external sources and to respond with messages that are optimal for the respective usage. The controllers are meant to be very thin classes with no business logic. 

A controller will defer any business logic to the service layer.

### HTML Controller

A HTML controller will interface with a Service use it's result to populate a HTML template. The return value will be the name of the template to display.

#### HTML Page

An HTML will be delivered using a Mustache template and a payload to populate the content.

### API Controller

The API Controller will interface with a service to perform operations or retrieve data. The controller will send and receive Response objects that are automatically serialized from and to JSON. In this layer, we will need to map between the Response object and the 

#### JSON Response

The UseCase objects are serializable into JSON via Jackson.

### UseCase



## Service Layer

### Domain

## Repository Layer

### Entity

## Database Layer
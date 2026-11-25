
### Spring web

Embeds [a Tomcat](https://tomcat.apache.org/) web server inside the application that can listen on port 8080 to receive http requests. With Spring web I’m able to use core annotations like 

`@GetMapping`: Used to get or read data from a server.

`@PostMapping`: Used to create new data or resources.

`@PutMapping`: Used to update or replace an entire resource.

`@DeleteMapping`: Used to delete a resource.

`@PatchMapping`: Used to update only a part of a resource.

These annotations let the endpoint define a behavior. 

A GET method endpoint (@GetMapping) or a POST method endpoint (@PostMapping) (also combined with a @Argument for graphql and @RequestBody for REST to define the properties or object type of the incoming). An UPDATE method with @PutMapping and finally a @DeleteMapping .

### Spring Data JPA


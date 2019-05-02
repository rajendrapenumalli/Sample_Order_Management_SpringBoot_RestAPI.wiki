Spring Boot REST API Jar  @: order-rest-backend-0.0.1-SNAPSHOT.jar
Spring Boot REST API Jar Located @: 
Command to Start REST API : java -jar order-rest-backend-0.0.1-SNAPSHOT.jar --server.port=9090
Sample Requests:
       Get All Orders:
            Request
        GET: http://localhost:9090/order

Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8

Accept-Encoding: gzip, deflate
Connection: keep-alive




Get Specified Order:
      Request
GET  http://localhost:9090/order/1


Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Encoding: gzip, deflate
Connection: keep-alive





Create Order:
       Request

       POST: http://localhost:9090/order



Content-Type: application/json

Connection: keep-alive
Content-Length: 60

Body:
    {"description": "Some test description", "costInCents": 200}
     
       Response:
                  HTTP/1.1 201 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Thu, 02 May 2019 16:24:52 GMT
  

      

Update Existing Order

      Request: 

                PUT http://localhost:9090/order/1

           

                Content-Type: application/json

                Connection: keep-alive



       Response:


HTTP/1.1 200 

Content-Type: application/json;charset=UTF-8

Transfer-Encoding: chunked

Date: Thu, 02 May 2019 16:52:15 GMT






Delete Oreder

   Request

    DELETE http://localhost:9090/order/1



    Response

HTTP/1.1 204 
Date: Thu, 02 May 2019 16:28:17 GMT
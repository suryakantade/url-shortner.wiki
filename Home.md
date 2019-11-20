Description: This is an url-shortener application which can short a long
Url and returns a short url which can be sent through sms or mail or apns or gcms . 
When you click on the tiny url request comes to application handler and redirected to original expended uri. 
I have 3 different implementations(Short URL, Get list of shortened url for any client, delete url) with POSTGRESQL and REDIS and MONGO to test its performance.

* Application Running on : Heroku
* DATABASE : >  
1.          POSTGRESQL(Heroku Postgresql, 10 connections 10mb data)
1.          REDIS(Redis lab, 20 connections 30mb data)
1.          MONGO(MONGO cloud, 500mb )
** ALL ARE RUNNING ON FREE/NON-PREMIUM SERVICES so performance is pretty bad, even my local setup with cloud db(postgresql, redis and mongo) is around 2.5 time faster
Factory Implementation type: REDIS, POSTGRESQL, MONGO

Code Repo: https://github.com/suryakantade/url-shortner

Postman Request Collection: https://www.getpostman.com/collections/20939a91831ad66a600b
# API Spec 

* API Detl: Short URL
1. Method type: POST
1. URI: urx.herokuapp.com/v1.0/client/shorten/{serviceType}
1. serviceType: MONGO, REDIS, POSTGRESQL
1. Request Header: clientId(Integer), authenticationKey(String), refreshKey(String)
1.  Request Body: 
{
    "redirectedUrl": "https://github.com/suryakantade/url-shortner/wiki",
    "expieryTime": 1573768584
}
1. Response Body:
{
   "responseObject": {
       "id": "5dd19f4a44423f000493b168",
       "redirectedUrl": "https://github.com/suryakantade/url-shortner/wiki",
       "token": "https://urx.herokuapp.com/mcqw3t",
       "expieryTime": 1573768584,
       "valid": true
   },
   "status": {
       "code": 1000,
       "desc": "SUCCESS"
   }
}


* API Detl: Handle short uri request
1. Method Type: GET
1. URI: urx.herokuapp.com/{token}
1. Token: From short api response token can be fetched
1. Response: User is redirected to redirected URL

* API Detl: List all configured short url for a client and a service type
1. Method Type: GET
1. URI: urx.herokuapp.com/v1.0/client/{clientId}/list/{serviceType}
1. serviceType: MONGO, REDIS, POSTGRESQL
1. Response:
{
   "responseObject": [
       {
           "id": 1,
           "clientId": 1,
           "redirectedUrl": "https://www.flipkart.com/grocery/packaged-food/breakfast-cereals/flakes/pr?sid=73z,u0u,bx9,jxt&otracker=categorytree&marketplace=GROCERY&fm=neo%2Fmerchandising&iid=M_a662d2ad-ba88-41a6-a2bc-5ba675f328a2_2_T3J5FUDMRJPV_MC.1SO5ACLPKVDK&otracker=clp_rich_navigation_2_2.navigationCard.RICH_NAVIGATION_Packaged%2BFood~Breakfast%2BCereals~Flakes_grocery-supermart-store_1SO5ACLPKVDK&cid=1SO5ACLPKVDK",
           "token": "https://urx.herokuapp.com/p9HBWS",
           "isSingleAccess": null,
           "expieryTime": "1970-01-19T10:39:28.584+0000",
           "acccessCount": 0,
           "isExpired": null
       }
   ],
   "status": {
       "code": 1000,
       "desc": "SUCCESS"
   }
}


* API Detl: Delete pre-configured uri
1. Method type: DELETE
1. URI: urx.herokuapp.com/v1.0/client/{clientId}/{token}{serviceType}
1. Response :
{
   "responseObject": true,
   "status": {
       "code": 1000,
       "desc": "SUCCESS"
   }
}

* API detl: Returns transaction log
1. Method Type: GET
1. URI: urx.herokuapp.com/v1.0/client/{clientId}/transactions?page=0&size=10&sort=createdOn,desc
1. Response :
{
   "responseObject": {
       "content": [
           {
               "id": "5dd19f4a44423f000493b169",
               "requestContext": {
                   "clientId": 1,
                   "authenticationKey": "123",
                   "refreshKey": "1qwe",
                   "token": null,
                   "serviceType": "MONGO",
                   "workflowType": "SHORTEN"
               },
               "createdOn": 1574018890284
           }
       ],
       "pageable": {
           "sort": {
               "unsorted": false,
               "sorted": true,
               "empty": false
           },
           "pageSize": 10,
           "pageNumber": 0,
           "offset": 0,
           "paged": true,
           "unpaged": false
       },
       "last": false,
       "totalPages": 6,
       "totalElements": 56,
       "first": true,
       "sort": {
           "unsorted": false,
           "sorted": true,
           "empty": false
       },
       "numberOfElements": 10,
       "size": 10,
       "number": 0,
       "empty": false
   },
   "status": {
       "code": 1000,
       "desc": "SUCCESS"
   }
}

* API Detl: Reading application log
1. Method Type: GET
1. URI: https://urx.herokuapp.com/actuator/logfile
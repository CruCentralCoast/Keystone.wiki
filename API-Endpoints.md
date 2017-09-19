This documents the expected API endpoints and behavior as of the Cru Central Coast Keystone 1.0.0 release.

## Campuses

## Community Groups

## Events

## Ministries

## Notifications

## Passengers

## Prayer Requests

## Prayer Responses

## Resources
All of the Resources endpoints are found at `<url>/api/resources/<endpoint>`  
___
### /
**GET**  
Returns a listing of all of the resources and their data.  
___
**POST**  
Creates a new resource.  
Required payload fields:  
```
{  
  url:URL,  
  type:('article', 'audio', 'video'),  
  title:string,  
  author:string
}
```
___
### /:id
**GET**  
`:id` is the id of the resource you are trying to look up.  
Returns all data for the resource with the provided id.  

Example: `<url>/api/resources/0342739457239487`
___
**PATCH**  
`:id` is the id of the resource you are trying to modify.
The payload would include any fields you want to modify.
___
### /find
**POST**  
Find is still a bit of a mistery to me. I will finish this one when I actually understand it.  
___
### /enumValues/:key
**GET**  
I'm not really sure on this one either.

## Resource Tags

## Rides

## Summer Missions

## Users
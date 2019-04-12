### Welcome to the Home Spider-REST-API wiki! :page_with_curl:
> I am hoping you have already gone through the installation phase.:pencil2:

According to the current workflow, there are two types of routes: :heavy_exclamation_mark:
> NOTE: ❌ POST PATCH and DELETE method is in development phase :bangbang:

| Request Type 	|      TYPE      	|        if data found in DB       	|       data not found in DB       	|             after request is send             	|
|:------------:	|:--------------:	|:--------------------------------:	|:--------------------------------:	|:---------------------------------------------:	|
|      GET     	|      idempotent 	|   read from DB and return data   	|        return empty array        	|                      N/A                      	|
|     POST     	| non-idempotent	|   read from DB and return data   	|        return empty array        	| crawl for the updated data and write it to DB 	|
|     PATCH    	|   idempotent	| return data will be updated soon 	| return data will be updated soon 	| crawl for the updated data and write it to DB 	|
|      PUT     	|   idempotent   	|          return success          	| return data will be updated soon 	| crawl for the updated data and write it to DB 	|
|    DELETE    	|   idempotent   	|  delete data and return success  	|          return success          	|                      N/A                      	|

### Types of the method for every request types:
| Request Type 	|    Brand data    	|    Brands data   	| Devices data (need Brand type) 	| Device data (need Brand type and device name) 	|
|:------------:	|:----------------:	|:----------------:	|:------------------------------:	|:---------------------------------------------:	|
|      GET     	|       read       	|       read       	|              read              	|                      read                     	|
|     POST     	| read then update 	| read then update 	|        read then update        	|                read then update               	|
|      PUT     	|      update      	|      update      	|             update             	|                     update                    	|
|     PATCH    	| update then read 	| update then read 	|        update then read        	|                update then read               	|
|    DELETE    	|      delete      	|      delete      	|             delete             	|                     delete                    	|

## Request types
### GET
- `/favicon.ico/` returns api icon.
- `/Brands` returns all companies and it's no. of devices.
- `/Brand/<enter company name>` returns given company and its no. of devices.
- `/Devices/<enter company name>` returns given company all gadgets and it's short info.
- `/Device/<enter company name>/<enter gadgets name>` returns all specs of a given gadget of the given company.
### POST
- `/API/new_user` creates a new user.
- `/API/login/` login for the existing user.
- `/Brands` returns all companies and its no. of devices and then crawl for latest data.
- `/Brand/<enter company name>` returns given company and its no. of devices and then crawl for latest data.
- `/Devices/<enter company name>` returns given company all gadgets and it's short info and then crawls for latest data.
- `/Device/<enter company name>/<enter gadgets name>` returns all specs of a given gadget of the given company and then crawl for latest data.
### PUT
- `/UPDATE/` add **LATEST DEVICES** and **RUMORS GADGETS** to the database.
- `/INCOMPLETE_DATA/` crawl specs of all un-crawled devices of any company.
### PATCH
- `/Device/DAILY INTEREST` gets the fan favorite and daily interest devices.
### DELETE
- `/REMOVE/<enter company name>/<enter gadgets name>/` delete the specs of a given gadget of the given company.

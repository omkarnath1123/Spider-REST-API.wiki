### Welcome to the Home Spider-REST-API wiki! :page_with_curl:
> I am hoping you have already gone through the installation phase.:pencil2:

According to the current workflow, there are two types of routes: :heavy_exclamation_mark:
> NOTE: ❌ POST PATCH and DELETE method is in development phase :bangbang:

| Request Type 	|      TYPE      	|        if data found in DB       	|       data not found in DB       	|             after request is send             	|
|:------------:	|:--------------:	|:--------------------------------:	|:--------------------------------:	|:---------------------------------------------:	|
|      GET     	| non idempotent 	|   read from DB and return data   	|        return empty array        	|                      N/A                      	|
|     POST     	| non idempotent 	|   read from DB and return data   	|        return empty array        	| crawl for the updated data and write it to DB 	|
|     PATCH    	| non idempotent 	| return data will be updated soon 	| return data will be updated soon 	| crawl for the updated data and write it to DB 	|
|      PUT     	|   idempotent   	|          return success          	| return data will be updated soon 	| crawl for the updated data and write it to DB 	|
|    DELETE    	|   idempotent   	|  delete data and return success  	|          return success          	|                      N/A                      	|

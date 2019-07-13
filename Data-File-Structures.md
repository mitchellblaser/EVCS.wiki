Data File Structures

## Client Stores
The client store folder (`%appdata%\clientstore\`) holds multiple files in it, one for each client which has been added to the system. They can be opened and edited through the New Client section of `frmDataEntry.vb`. 
The file is layed out as follows:

| Line # 	| Data Value     	| Data Type 	|
|--------	|----------------	|-----------	|
| 001    	| First Name     	| String    	|
| 002    	| Last Name      	| String    	|
| 003    	| Phone Number   	| String    	|
| 004    	| Email Address  	| String    	|
| 005    	| Street Address 	| String    	|

## Equipment Stores
The equipment store folder (`%appdata%\equipmentstore\`) holds multiple files in it, one for each piece of equipment which has been added to the system. They can be opened and edited through the New Equipment section of `frmDataEntry.vb`. 
The file is layed out as follows:

| Line # 	| Data Value     	   | Data Type 	|
|--------	|----------------	   |-----------	|
| 001    	| Equipment Name    	   | String    	|
| 002    	| Equipment Manufacturer   | String    	|
| 003    	| Quantity Available   	   | String    	|
| 004    	| Price Per Piece Per Day  | String    	|

## User Store
The user store file is special, as it is encrypted. As of the moment, it is also special because it uses a '.txt' file instead of an _EventSolutions Data File_, because that file type didn't exist when this was made.
It is encrypted with a caesar cipher (+7 characters) so it can't be easily read, but I plan to make the encryption method better later when I have time.
The file is layed out as follows:

| Line # 	| Data Value                            	| Data Type                       	|
|--------	|---------------------------------------	|---------------------------------	|
| 001    	| Username                              	| String                          	|
| 002    	| Password                              	| String                          	|
| 003    	| Privilege Level                       	| String (Administrator/Standard) 	|
| 004... 	| Username, Password, Privilege, Contd. 	|                                 	|
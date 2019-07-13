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

## Hire Stores
The hire store folder (`%appdata%\hirestore\`) holds multiple files in it, one for each hire which has been added to the system. They can be opened and edited through the New Hire section of `frmDataEntry.vb`. 
The file is layed out as follows:

| Line # 	| Data Value     	      | Data Type 	|
|--------	|----------------	      |-----------	|
| 001    	| Client Name  	              | String    	|
| 002    	| Check Out Date              | Date            |
| 003    	| Check In Date   	      | Date            |
| 004    	| Equipment Name              | String    	|
| 005    	| Hired Quantity              | String    	|
| 006    	| Price (For all pieces*)     | String    	|
| 007...    	| Eq. Name, Quantity, Price.  | Strings    	|

*The price listed in the file is the total cost for the quantity of the equipment hired. 
 It is calculated by `CostPerPiece * QuantityHired`. It does not accommodate for the amount of days that the equipment has been hired for - It's only one day. That is calculated once the data is loaded into the solution (`EquipmentPriceForAllQuantity * ( HoursHiredFor / 24 )`).
Also, lines 7 and beyond are repeated for each item that the user's hired. This absolutely has to be at the end of the file 'cause we loop through the rest of the file until the end to get all of the list boxes back up to date on open.

## Settings Store
The settings store holds (only) the Max Size for the Equipment, Hire and Client lists of strings (at the moment). This will eventually be adjusted in the settings menu of the application but for now it's only adjustable via the file.
For additional information about the file if you're offile, see `/settings/README.txt`. Otherwise, the file is layed out as shown below:

| Line # 	| Data Value     	| Data Type 	|
|--------	|----------------	|-----------	|
| 001    	| Equipment MAX    	| String    	|
| 002    	| Client MAX      	| String    	|
| 003    	| Hire MAX   	        | String    	|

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
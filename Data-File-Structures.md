Data File Structures

## Client Store
The client store folder (`%appdata%\clientstore\`)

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
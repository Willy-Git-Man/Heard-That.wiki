`Songs`
| id  | int |
| ------------- | ------------- | 
| artist_name  | varchar  | 
| song_name| varchar | 
| song_url | varchar | 
|userId | int | 

`userId` references `User` table


-------------------


`Users`
| id  | int |
| ------------- | ------------- |
| username | email |
| email | email |
| hashedPassword | hashedPassword |


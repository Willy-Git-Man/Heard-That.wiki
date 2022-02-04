`Songs`
| id  | int |
| ------------- | ------------- | 
|userId | int | 
| artist_name  | varchar  | 
| song_name| varchar | 
| song_url | varchar | 


`userId` references `User` table


-------------------


`Users`
| id  | int |
| ------------- | ------------- |
| username | varchar |
| email | varchar |
| hashedPassword | varchar |
| createdAt | Date |
| updatedAt | Date |


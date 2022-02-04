`Songs`
| id  | int |
| ------------- | ------------- | 
|userId | int | 
| artist_name  | varchar  | 
| songName| varchar | 
| songUrl | varchar | 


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


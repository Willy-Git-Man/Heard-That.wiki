`Users`
| id  | int |
| ------------- | ------------- |
| username | varchar |
| email | varchar |
| hashedPassword | varchar |
| createdAt | Date |
| updatedAt | Date |


-------------------

`Songs`
| id  | int |
| ------------- | ------------- | 
|userId | int | 
|albumId | int | 
| songName| varchar | 
| artistName  | varchar  | 
| songUrl | varchar | 
| createdAt | Date |
| updatedAt | Date |


`userId` references `User` table |
`albumId` references `Albums` table


-------------------


`Albums`
| id  | int |
| ------------- | ------------- |
| userId | int |
| title | varchar |
| albumUrl | varchar |
| createdAt | Date |
| updatedAt | Date |

`userId` references `User` table


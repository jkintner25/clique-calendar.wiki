![Clique Calendar (1)](https://user-images.githubusercontent.com/95717139/182257766-6746fa05-815e-4eb1-9912-e4a66a0712e1.png)

# Tables:
### Users
| Users           | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              | False     |    int      |  PK(SERIAL) |    N/A      |
| username        | False     | string(30)  |     N/A     |    NO       |
| email           | False     | string(255) |     N/A     |    NO       |
| hashed password | False     | string(255) |     N/A     |    NO       |

### Calendars
| Calendars       | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              | False     |    int      |  PK(SERIAL) |    N/A      |
| title           | False     | string(30)  |     N/A     |    NO       |
| userId          | False     |    int      |     FK      |    NO       |

### Events
| Users           | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              | False     |     int     |  PK(SERIAL) |    N/A      |
| title           | False     | string(30)  |     N/A     |    NO       |
| date            | False     | string(20)  |     N/A     |    NO       |
| time            | False     | string(20)  |     N/A     |    NO       |
| userId          | False     |     int     |     FK      |    NO       |
| calendarId      | False     |     int     |     FK      |    NO       |
| createdAt       | False     |  timestamp  |     N/A     |    NO       |
| updatedAt       | False     |  timestamp  |     N/A     |    NO       |

### Messages
| Users           | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              | False     |     int     |  PK(SERIAL) |    N/A      |
| content         | False     | string(100) |     N/A     |    NO       |
| userId          | False     |     int     |     FK      |    NO       |
| calendarId      | False     |     int     |     FK      |    NO       |
| createdAt       | False     |  timestamp  |     N/A     |    NO       |
| updatedAt       | False     |  timestamp  |     N/A     |    NO       |
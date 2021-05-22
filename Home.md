# Welcome to the Todo_list_backend RESTful info!

## We have 9 endpoint

### GET method

#### all todo list 

- `http://52.179.120.20:5039/api/todo/todolist`

#### all todo task in specific todo list
- `http://52.179.120.20:5039/api/todo/{todo_no}/allTasks`

### POST method

#### add todo list 

- `http://52.179.120.20:5039/api/todo/todolist`

  body (JSON):

        "owner": "Oralita Panomete",

        "description": "Test Todo I guess",

        "date": "2021-05-22",

        "title": "Test Todo Today again"

#### add todo task in the specific todo list

- `http://52.179.120.20:5039/api/todo/{todo_no}/addTask`

body (JSON):

        "task": "Test task in test todo 4",

        "description": "Yeah man I just test task in test todo"


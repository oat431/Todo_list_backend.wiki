# Welcome to the Todo_list_backend RESTful info!

## We have 9 endpoint

-------------------------------------------------------------------
### GET method

#### all todo list 

- `http://52.179.120.20:5039/api/todo/todolist`

#### all todo task in the specific todo list

- `http://52.179.120.20:5039/api/todo/{todo_no}/allTasks`

--------------------------------------------------------------------

### DELETE method

#### delete todo list by todo_no

- `http://52.179.120.20:5039/api/todo/todolist/{todo_no}`

#### delete todo task in todo list by task_no

- `http://52.179.120.20:5039/api/todo/15/delteTask/13`

----------------------------------------------------------------------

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
-----------------------------------------------------------------

### PUT method

#### update the specific todo list 

- `http://52.179.120.20:5039/api/todo/todolist/{todo_no}`

   body (JSON):

        "description": "Test update Todo I guess",

        "date": "2021-05-22",

        "title": "Test update Todo Today"

#### update the specific todo task in the todo list

- `http://52.179.120.20:5039/api/todo/{todo_no}/updateTask/{task_no}`

   body (JSON) :

        "task": "Test update task in todo list",

        "description": "Yeah man I just update task in test todo"

#### update the todo task status 

- `http://52.179.120.20:5039/api/todo/{todo_no}/updateStatus/{task_no}/{status}`

   body (JSON) :

         "status": 1

   ** status is 1 or 0 it represents a true and false
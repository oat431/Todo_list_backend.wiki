# PUT method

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
# Todo List using command line using Node process
i built a fully functional Todo list manager without any ui user can just use this project with the help of only command. it allows users to add,edit, delete, change status, filter, etc.

## features
1. Add a new tasks to todo list 
2. List all the task saved by the user
3. Update the saved task
4. Delete the tasks
5. Change status of task as done
6. Filter task pending/done
7. Search tasks
8. overdue Detection
9. uses chalk for coloured cli output

## installation

1. Clone the repository from github

https://github.com/sudhir-kumar999/weekend-1-project-cli-based-todo.git

2. Go to project folder using
cd folder_name

3. install dependencies
npm install

## usage example how you can interact with my project
1. for Adding task

use command--
-->node todo.js add "task_name" date_of _completion
like
node todo.js add "sudhir kumar singh" 4/25/2026
Note--> date must be in the format of day/month/year

2. List / show all the tasks

use command---
node todo.js list

3. Change status of your todo

use command--
node todo.js status id_of_the_todo

you can copy the id of the todo from your todo.json file
node todo.js status 1777115487009

4. update task

use command--
node todo.js update task_id "new task to be updated"

like
node todo.js update 1777115487009 "task are edited"

5. Delete Task from your todo

use command--
node todo.js delete task_id

like 
node todo.js delete 1777115487009

6. Filter by status pending or done

use commands--
node todo.js list --status=pending
node todo.js list --status=done

7. You can in your todo using your task

use command--
node todo.js search task_name"
Note:- task name must be same as in your todo

like
node todo.js search "sudhir kumar singh


8. Know how to use feature 

use command--
node todo.js help

## Overdue detection are added
when you list all the task of todo it show overdue detection it means the task which are not completed on time show overdue message 


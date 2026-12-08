# Introduction

I followed [FreeCodeCamp's Python API Development Comprehensive Course](https://www.youtube.com/watch?v=0sOvCWFmrtA) presented by [Sanjeev Thiyagarajan](https://www.linkedin.com/in/sanjeev-thiyagarajan-690001163/) for this project.
<br><br><br><br>

## Strategies I used to learn the technologies and understand the codebase

### I coded with Sanjeev

I started a new project on my machine. When he coded a function, I would pause the video, type it, reread it and make sure I understand how it connects with the rest of the codebase.

### I gave myself exercises.

For example, I would first write tests for votes, made sure they were successful, then check if his implementation matched mine. Most of the time it did.

When he was teaching how to get the total number of votes for each post, I paused the video, deleted the code and tried to write the SQL query myself. When it didn't work, I would rewatch that section and retry to write the query. 

I came up with two more queries to write: the query to get the total number of posts for each user and the query to get the total number votes a user had in the system.

### I solved errors or I debugged the code

When an error occured, I would read it to identify what caused it. Some errors would tell you what to do to solve them like when I had to download the httpx2 package to run tests.

If I didn't understand the error or there was no proposed solution, I would reread the code to make sure there was no typing or syntax error.

If there was no syntax error, I will search the error message on the internet. I would usually find a couple reasons why the error was generated. 

Sometimes I would find solutions. I would adapt those solutions to my code and run it like when the environment variables were not loaded in my code.

Errors for which I couldn't find a solution, I came up with one like when I the get post api returned a list of tuples rather than a list dictionaries.

Sometimes I did not have an error but the code didn't work as intended (logic error) like when the docker image contained files and folder I had included in the dockerignore file. The dockerignore file tells Docker which files and folders should be excluded when producing an image.
<br><br><br>

# Challenges I faced or Bugs I Solved

## First Challenge

When I was working on an api to get all post and their number of votes, I got the following error:

<img width="1366" height="768" alt="Get all post api error" src="https://github.com/user-attachments/assets/52c1290c-57b6-45f4-a9eb-74ba7707dddd" />
<br>

The above error occurs when FastAPI cannot convert an object to JSON.



The next screenshot has the code that caused the error.

<img width="851" height="498" alt="Screenshot From 2026-12-07 07-42-38" src="https://github.com/user-attachments/assets/0118759b-5eaa-4055-922b-217e8200f9e3" />
<br><br>




I then checked the type of the object returned from the database. It was a list.

<img width="799" height="45" alt="Screenshot From 2026-12-07 07-52-13" src="https://github.com/user-attachments/assets/997ca57e-6882-45b5-85ca-b1ab3762e347" />

<img width="1078" height="101" alt="Screenshot From 2026-12-07 07-53-50" src="https://github.com/user-attachments/assets/f2d7ff1c-3203-4bbc-9b65-0acaf41c0f2b" />
<br><br>



Next, I checked the type of the first item in the result list. It was a Row. Row is like a tuple in python. 

<img width="980" height="91" alt="Screenshot From 2026-12-07 08-06-10" src="https://github.com/user-attachments/assets/acbd4613-d9f3-49be-a17a-ee2b3dab8ec2" />

<img width="1058" height="97" alt="Screenshot From 2026-12-07 08-06-53" src="https://github.com/user-attachments/assets/59b07425-6380-4cdb-9749-3806d3081526" />
<br><br>

Lastly, I converted the list of rows to a list of dictionnaries.

<img width="830" height="71" alt="Screenshot From 2026-12-07 08-22-15" src="https://github.com/user-attachments/assets/c3df2434-4c28-4fda-9745-7f3d9bf4f977" />
<br><br>

The next screnshot is of the api result in Bruno.

<img width="1299" height="736" alt="Screenshot From 2026-12-07 08-23-41" src="https://github.com/user-attachments/assets/f4076903-1205-4427-99ca-6a6fc851c587" />
<br><br>

## Second Challenge
I wanted the app to use environment variables to store sensitive information like the database password and jwt secret key. I wrote the code for the configuration file that will initialize the variables when the app is started. Pydantic kept throwing validation errors. It said the variables were missing. The screenshot of the error:

<img width="1304" height="548" alt="Screenshot From 2026-12-07 08-58-04" src="https://github.com/user-attachments/assets/557d0ab6-7b7e-4369-9214-440c0bd6ee58" />
<img width="1304" height="550" alt="Screenshot From 2026-12-07 08-58-25" src="https://github.com/user-attachments/assets/2ef766da-95e7-48ce-9b0b-9c57ca46ac3b" />
<br><br>

The code of the configuration file:
<img width="830" height="608" alt="Screenshot From 2026-12-07 09-17-44" src="https://github.com/user-attachments/assets/7eb7c532-08ff-41e4-b6e3-4ef3472d5f10" />
<br><br>

I suspected that the environment variables were not loaded when the app started and wrote code to solve this. Pydantic stopped throwing the validation error.

<img width="830" height="608" alt="Screenshot From 2026-12-07 09-24-23" src="https://github.com/user-attachments/assets/71703a60-a894-4f59-8fbd-6ab8d50e735f" />
<br><br>



## Third Challenge

I got an SQL connection error when I used GitHub actions. The application uses two databases: one for production and another one for testing. From the error message, the application was trying to connect to the production database. I have written instruction in the build-deploy workflow to only create a testing database. I commented out the line of code responsible for creating tables for the production database. The app stopped throwing an error.

<img width="1286" height="590" alt="Screenshot From 2026-12-08 06-54-29" src="https://github.com/user-attachments/assets/0cf3f385-b03d-4322-86fe-3f78bedb6991" />
<br>
<img width="679" height="574" alt="Screenshot From 2026-12-08 07-16-08" src="https://github.com/user-attachments/assets/5fe28b3a-4722-45dd-9147-ed53cf332767" />
<br>
<img width="1296" height="601" alt="Screenshot From 2026-12-08 07-25-22" src="https://github.com/user-attachments/assets/7c36fd5c-8767-46af-9cb4-6277db4f5544" />
<br><br>


## Fourth Challenge
My docker image contained files and folder I added in my dockerignore file. The dockerignore file contains all files and folder that are supposed to be excluded from the image. This was because I was using a bind mount.






# What to improve

- Use the latest syntax for SQLAlchemy
- Use the latest version of bcrypt
- Use Alembic to initialize tables
- Add an env.example file
- A user should not be able to vote his own post


# Technology

- Python
- FastAPI
- Pydantic
- SQLAlchemy
- Alembic
- Pytest
- Git
- GitHub
- Docker
- GitHub Actions

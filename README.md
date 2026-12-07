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
I got this error when I was working on the codebase to make it use environment variables for the database connection and secret key.
<img width="1304" height="548" alt="Screenshot From 2026-12-07 08-58-04" src="https://github.com/user-attachments/assets/557d0ab6-7b7e-4369-9214-440c0bd6ee58" />
<img width="1304" height="550" alt="Screenshot From 2026-12-07 08-58-25" src="https://github.com/user-attachments/assets/2ef766da-95e7-48ce-9b0b-9c57ca46ac3b" />
<br>

The code of the configuration file:
<img width="830" height="608" alt="Screenshot From 2026-12-07 09-17-44" src="https://github.com/user-attachments/assets/7eb7c532-08ff-41e4-b6e3-4ef3472d5f10" />
<br>



I wanted my app to use a .env file. This file is a file where you save sensitive information like your database password. You are not supposed to upload it to GitHub. I had written the code for the config file that will load the .env file and initialize environment variables. The app kept throwing an error that missing variables. I had written the code exactly as instructed in the Pydantic documentation. I watched tutorials to check if I had a made mistake. I even use AI to check if I had written something wrong. All these options showed the code is well written. I was frustrated. I started suspecting that the .env file was not loaded by the app. I ended up searching to stack  overflow to see if someone else had the same problem. I found two solutions. One used dotenv  and the other used the operating system to load environment variables in the app. I started viewing AI as a tool that gives the most popular solution. There is a high chance it won’t be useful if you have a very specific problem.



I had an error that the postgres user could not authenticate. I spent over an hour trying things to solve the error. This was because the connection string was not properly written. I had another error in my the docker-compose file where I wrote commmand instead of command.  Docker kept pointing to this line but i did not understand the error message. I spent time rebuilding docker containers. Typing errors and mispelling are scary.
PostgreSQL docker images do not work with volumes from different versions. I had an error when I use a version 19 image on a version 18 volume.
If you use a bind mount, your dockerignore file will not be read.
My dockerignore file was not read when I created docker containers on my machine but it showed it was loaded when the image was created. This was because I was using a bind mount.
I ran into an issue trying to push the code to GitHub. I had to create a personal access token to connect to my GitHub. I was using the right password.
models.Base.metadata.create_all(bind=engine) 	caused an error when I tried to run pytest with GitHub actions. I believe it was trying to connect to the database when no database was created for the main app. It was the test database that was created which I wanted. I did not want the production database to be created. I commented the line of code.

the postresponse schema with capital P doesnot work.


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

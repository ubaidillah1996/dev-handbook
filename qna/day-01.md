# Day 01: Q&A log

## Questions I got wrong or hesitated on

### Q: (write the question)
- My answer:
- Correct answer, in my own words:
- Why I missed it:

(copy this block for each question)

## Quiz from DeepSeek (Task 1 code)

### Q1:
In an interview, if they ask: "Why do we use environment variables instead of just hardcoding the database password directly into the code? And what happens if we accidentally push the .env file to GitHub?" — What is your answer?

- My answer:

can be hacked, if the server down will lose the data user. use environment variable so can switch if server dead, without interrupting user experience, and the code nothing need to be changed except the api and the api key. (swithcing model)

if push .env to github, vscode will warning before we commit, because its prohibited. second, data can be breach, and hacker can use our acc and costing or make lost so much, or spending money to pay the api used.

- Correct answer, in my own words:

environment variable for security and configuration. dont hardcoded, anyone can sees the code or hacker. then put in .env, and just say DB_PASSWORD. the secret kept outside.

configuration : for the exat same code can be run in another machine. just change .env file. no code changed needed.

### Q2:

Kilo just created a .gitignore file.

Imagine you are reviewing a Pull Request from a junior developer. They accidentally added node_modules/ to the repository because they forgot to add it to .gitignore.

What is node_modules/, why should it never be committed to Git, and how do you fix it after it has already been pushed?

- My answer:

node modules its use for virtual environment, so two project can be use different verison at the same library. docker much easer.

why never should be commited to git, ikd, maybe we dont want outsider have access the structure of our project. how to fix, im sorry, idk

- Correct answer, in my own words:

1. what is node modules? where spesifik prpject dependencies are stored. when u run npm install, nodes dowloand all librabries. allow project a run react v18 while prpject b uses react 17 without fighting. node_modules for js only.

2. why should never be commited?

size : can be toned of thousand. if u commit everytime git clone, it takes forever.
reproducibility : no need to commit, because the moment u run npm install. as long as commit packaje,.json and pakacge-lock.json, git nkow exatcly wich vertions to be downloaded.

3. how to fix? 
ask git to stop without deleting. git rm -r --cached node_modules
git commit -m "Stop tracking node_modules"
git push

### Q3:

Let's say you just fixed a bug in server.js. You are working locally.
Explain the difference between these three commands in your own words:

1. git add server.js

2. git commit -m "Fix database connection bug"

3. git push origin main

- My answer:

1. after fix the code, use this add to specific file touched, can be tracked
2. the commit : easy to track what is happening
3. push back to the main. so everything continue run smoothly

- Correct answer, in my own words:

got the right answer. no need to fill this part

### Q4:

Since we are building a Secure Document Vault, we need to protect the routes so only logged-in users can see their documents.

In Node.js/Express, we use Middleware for this.

Can you explain what a Middleware is, and how you would use one to check if a user is authenticated before they access a file? (Just explain the concept, no need to write the code).

- My answer:

middleware is using for authentication and authorization like oath. purpose, authen who can enter, authozitaion, who can see user part, who use admin part.

- Correct answer, in my own words:

middleware run between the incoming request and the final route handler.
when a user request a file, the middldeware intercept the request. check the user header (JWT). verifying it and if user have permission.

valid, contniue next. if not, return 401, unautohirize

### Q5:

For a Document Vault, users will upload PDFs or images. Storing large files directly in a PostgreSQL database is usually a bad idea.

Instead, we typically use cloud storage like AWS S3.

In an interview, they will ask: "How do you securely allow a user to upload a file to AWS S3 without exposing your AWS Secret Keys to the frontend browser?"

- My answer:

im sorry, never know about this

- Correct answer, in my own words:

1. frontend user select file and upload, then send request to backend
2. backend check if the user login, if yes, use aws sk to generate pre-sigend url. like vip ticket. tempotray, expired in 5 minuts,. and allow upload specific file ony.
3. backend, send this temporary url back to react frontend
4. frontend use the url to file direclty to aws s3

amazing, why?

aws secret key never leave behind
the heavy file goes direct from browest to aws s3. doesnt passs thought node.js backend. backend nver overloaded.

## Rating (1 to 5)
- Agile vs Waterfall:
- 12-Factor (1 to 6):
- Git and Kilo workflow:
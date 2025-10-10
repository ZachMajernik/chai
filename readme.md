# Project: Chai (Chat + AI)

This repository contains the source code for the "Chai" command-line AI chat application, developed as part of the DBT230 course.

## Author

**Name:** Zachery Majernik

## Lab 1: Flat-File Persistence

This lab focuses on building the foundational persistence layer using a simple flat-file (JSON) system. The goal is to establish a performance baseline for file I/O operations, which will serve as a benchmark for subsequent labs involving more advanced database technologies.

QUESTIONS---------------------------

1. What are two different designs you contemplated for your multiple conversations implementation?

    I considered at first having each user id having its own folder within the data folder that would hold all conversations for each user but I decided that this may get hard to sort through.
    The design i settled on was setting up the index file like this "'User_ID': {'thread_name_1': filepath, "thread_name_2": filepath}" so that the index kept track of each users different conversations and I didnt need any extra folders in the data folder. Every file was just named like "UserID_ThreadName.json".

2. A vibe coder wants to make a quick MVP (minimum viable product) over the weekend that handles chat threads with AI models. Do you recommend using JSON files for persistence? Why?

    I would because it is a very quick and easy way to save and load data if you want to only work within one project file.

3. You are interviewing at OpenAI. The interviewer asks if you would use raw JSON files to store user chats or if you would use a database or other form of persistence and to explain your choice. How would you reply?

    I would use a larger database that can be stored off of the users computer to store data for a large AI model like ChatGPT because it takes in so much data all the time it would be inefficient to store it on the users computer.

4. What did you notice about performance using this file storage method?

    I noticed that finding and loading the conversations was always really quick (less than 0.02 seconds consistantly) because the program did not have to go far to get to the data.
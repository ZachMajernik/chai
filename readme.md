# Project: Chai (Chat + AI)

This repository contains the source code for the "Chai" command-line AI chat application, developed as part of the DBT230 course.

## Author

**Name:** Zachery Majernik

## Lab 2: changing to MongoDB

Questions:

1) performance:

    flat file persistance was consistantly over 14 times faster than mongoDB in append performance over the different conversation sizes

    flat file was also over 6 times faster when it came to reading full conversations

    this difference is becasue flat file persistance is stored closer to the project so it takes less time to go back and forth between where the data is stored and where the code is running

2) Atomic operations

    Atomic means that operations either happen in full or not at all, if even one part of an operation does not work, the entire thing does not happen

    in this application, being atomic is important because multiple users could be using it and cause data to be pushed at the same time. if it is not atomic one could overwrite the other. with MongoDB being atomic, it ensures that each push happens one at a time and neither can overwrite the other.

3) flat file vs Mongo at bigger capacities

    with large amounts of users, finding all the threads for a specific user would be very slow compared to mongo because the larger the amount of files, the slower it is to search through them

    if you want to load a specific conversation, flat file has to load the entire json which can be slow, but mongo loads by the document with queries so it is much faster

    the more users you end up with, the larger the files have to be which take longer to search through and make the applications take up exponentially more space, mongoDB has much larger storage limits which is better for larger applications with millions of users

4) Data modeling design challenge

    the benefit of the embedded design is that all the messages are stored in a single document so loading them all only requires one query

    The benefit of the seperated method is that it is more scalable because each message is its own document and you can get indivdual messages without getting them ALL which makes reads and writes faster

    I would choose the seperated method when I know that my application is going to support threads that are hundreds of messages long

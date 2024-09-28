##  Welcome to the drf_chunk_upload wiki!  ##

In this project, our team's intention is to make the process of uploading large files faster and easier for users.
This project receives any type of video format and sends it chunk by chunk to the server. This type of file sending transfers less load to the server and increases the upload speed.

##  The work process ##

First, you have to install the package in the terminal of your project

  pip install ChunkUpload  

Use the code above to install

After installing the package, you must enter the package in the INSTALLED_APPS section of the project
use this -->  'chunk_upload'

After that, import the project to the place where you are going to use it and now everything is ready!

##  How does the code work?  ##

First, you need to give the video length to the server to start working.
In response, the server will return the upload ID, chunk size, and chunk number.
As you know, the progress at the start of the upload is zero.
If this process is done correctly, the server will return you a status of 201.
If you receive the status 201, be ready for the next step, Otherwise, come back and fix your problem.

In the next step, you have to send the file to the server along with the chunk number and upload ID. Pay attention to the errors you encounter on the way.
If the server returns the status 201 to you again, it means that your work has been done correctly

If the received chunks are equal to the total number of chunks, the server recognizes that the upload is complete and connects the received chunks together and saves a complete file in the database.

By default, the storage location in the database is named "complete". But if you want, you can change the name of the storage location in the models section of the project.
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

## Objective of this project is to manage uploading content to a Web Site  
A common feature in web applications is to let users upload files to the server. The HTTP protocol documents the mechanism for a client to upload a file, and our favorite web framework Flask fully supports it. 

Suggestion is to READ the CODE, lots of comments and start implementing.  
See [app_content.py](https://github.com/nighthawkcoders/pages_python/blob/main/contenty/app_content.py) and the hacks in the file. Note the import secure_filename from werkzeug.utils. 

### A Basic File Upload Form  
See [content.html](https://github.com/nighthawkcoders/pages_python/blob/main/contenty/templates/contenty/content.html).  
From a high-level perspective, a client uploading a file is treated the same as any other form data submission. In other words, you have to define an HTML form with a file field in it.  The HTML `<input type="file">` defines a file-select field and a "Browse" button for file uploads. 

An HTTP multipart request is an HTTP request that HTTP clients construct to send files and data over to an HTTP Server. It is commonly used by browsers and HTTP clients to upload files to the server.    
            `<form id="upload" enctype="multipart/form-data" action = "{{url_for('content.upload')}}" method = "POST">`  
The enctype attribute defines how the browser should format the data before it is submitted to the server.  
multipart/form-data: This format is required when at least one of the fields in the form is a file field.

### Refer to the files in [contenty](https://github.com/nighthawkcoders/pages_python/tree/main/contenty) folder and start implementing uploads in your sponsor project.


Hack #1 add additional content
Additional Content
* Video, Comma Separated Values (CSV), Code File (py,java)
* Add additional capabilities to support needs of your project. Think about how to use uploads for different parts of System
    * About Page with user specific uploads
    * Thumb nail for User Login
    * etc

Hack #2 add additional description and capabilities  
* Establish a database record that keeps track of content and establishes meta data versus current list implementation
    * Combine Note and Image upload into single blueprint and MVC.  Most pictures have notes and vice-versa,
    * Consider adding user, you may want to filter Uploads/Notes to the logged in user, this can be done within same model.
    * Add description to Upload, or add Image to Note.  Description should be Markdown.
* Think about easier UI for user of Note and Images uploads

Hack #3 establish a strategy to manage data being stored through Amazon S3 bucket
* AWS S3 Object Container is a system used to manage content
* AWS would replace putting Upload on local file system, but all the database features from Hack #2 would remain.
* S3 Bucket Concept: https://www.youtube.com/watch?v=-VVC7uTNJX8

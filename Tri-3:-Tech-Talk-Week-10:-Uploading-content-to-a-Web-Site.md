### Uploading content to a Web Site  
A common feature in web applications is to let users upload files to the server. The HTTP protocol documents the mechanism for a client to upload a file in [RFC 1867](https://tools.ietf.org/html/rfc1867), and our favorite web framework Flask fully supports it. 

import os  
from werkzeug.utils import secure_filename

### A Basic File Upload Form

From a high-level perspective, a client uploading a file is treated the same as any other form data submission. In other words, you have to define an HTML form with a file field in it.  The HTML `<input type="file">` defines a file-select field and a "Browse" button for file uploads. See [content.html](https://github.com/nighthawkcoders/pages_python/blob/main/contenty/templates/contenty/content.html)

An HTTP multipart request is an HTTP request that HTTP clients construct to send files and data over to an HTTP Server. It is commonly used by browsers and HTTP clients to upload files to the server.    
            `<form id="upload" enctype="multipart/form-data" action = "{{url_for('content.upload')}}" method = "POST">`  
The enctype attribute defines how the browser should format the data before it is submitted to the server.  
multipart/form-data: This format is required when at least one of the fields in the form is a file field.


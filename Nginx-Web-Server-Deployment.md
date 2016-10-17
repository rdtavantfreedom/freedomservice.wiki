
Deployment on Nginx server:
1.	We need to download nginx server from internet:
http://nginx.org/en/download.html
download stable version -> nginx/Windows-1.10.1.zip files
 
Extract it to your local drive.
2.	Open node.js for particular ng1-template and run “gulp build-dist”
 
Once above commands executed successfully. “.dist” folder will be created inside folder
“..\ng1-template-freedom\.build”
 
3.	Open .dist folder and copy all the files
 
4.	Go to nginx folder and create a custom folder and paste whatever you have copied from .dist folder.
 
5.	Open nginx.conf from “[drive]:\nginx\nginx-1.10.1\conf” in notepad editor 
Change the folder name to your custom folder name
 
Note: if you have different files for e.g. hello.html, replace index.html to hello.html. even you may change the port number.
6.	Open command prompt and redirect to nginx folder and run 
	start nginx  
	your server will run
Useful commands:
	nginx -s quit 
	nginx -s reload
	tasklist /fi "imagename eq nginx.exe"

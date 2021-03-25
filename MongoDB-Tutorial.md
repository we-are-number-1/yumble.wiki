Docker Windows Tutorial
(I don't have a Mac so I can’t do a Mac tutorial, if you use ubuntu you should already know what your doing)

Docker is an OS-level virtualization software that allows developers to easily create containers for virtually any application. In this case we will be making MongoDB containers

* Download from here https://docs.docker.com/docker-for-windows/install/ <br>
![Install docker destop on windows](https://user-images.githubusercontent.com/49140391/112402264-13ec3480-8d71-11eb-9d15-22057e036eab.png)

Install this thing<br>
![2](https://user-images.githubusercontent.com/49140391/112402346-4007b580-8d71-11eb-9305-9c13a16b3500.png)
<br> ![3](https://user-images.githubusercontent.com/49140391/112402388-544bb280-8d71-11eb-9220-7bcef78ed75a.png)


* After installation is finished open Docker.
* Click on Images and you should see Nothing.
<br> ![4](https://user-images.githubusercontent.com/49140391/112402485-7c3b1600-8d71-11eb-851b-f14e28bdba3a.png)

* Open Command Prompt and run “docker pull mongo”
<br> ![5](https://user-images.githubusercontent.com/49140391/112402518-8d842280-8d71-11eb-8587-42e8c5d71b60.png)


Now in Docker you should be able to see the Mongo Image
<br> ![6](https://user-images.githubusercontent.com/49140391/112402570-a5f43d00-8d71-11eb-9871-565ff1a69981.png)

* Now click on the run button on the right, for the run button to appear you must hover over the image.
* Expand the Optional Settings and set the Local Host port number. In my case, I set it to 9000 but the value does not matter. 
* Then run.
<br> ![7](https://user-images.githubusercontent.com/49140391/112402573-a7256a00-8d71-11eb-8c76-d514a28b6285.png)

* Now you have a local MongoDB running on localhost:9000
<br> ![8](https://user-images.githubusercontent.com/49140391/112402576-a8569700-8d71-11eb-8ccf-514fb01f27d1.png)

* To check the connection you can use any DB browser.
* This is an example from intellij. The red outline means the connection is working.
<br> ![9](https://user-images.githubusercontent.com/49140391/112402580-a987c400-8d71-11eb-8325-698a913aa5ce.png)



Welcome to the studyingAPI_bookInfo wiki! <br>

This project is for using NAVER book search api.<br>
You can get information of api <a href="https://developers.naver.com/docs/search/book/">here</a>.<br>
<br>
You should get your own key, and change the values of clientId and clientSecret.<br>
<br>
Also, you should add library(json-simple-1.1.1.jar inside the file named resources) to the project to avoid error.<br>
When you are using Spring Framework, you can do this by easily adding one dependency as below.<br>
<code>
< dependency ><br>
    < groupId >com.googlecode.json-simple< /groupId ><br>
    < artifactId >json-simple< /artifactId ><br>
    < version >1.1.1< /version ><br>
< /dependency ><br>
</code><br>
<br>
Comments are what I used for debugging, so running the code with them un-commented might help you understand the code.<br>
<br>
Function named accessSpecific is for searching more specific information.<br>
There, you can choose either to use json or xml, but cannot use it at the same time.<br>
<br>
Thank you very much! : D<br>
Please enjoy!<br>
Welcome to the studyingAPI_bookInfo wiki!

This project is for using NAVER book search api.
You can get information of api <a href="https://developers.naver.com/docs/search/book/">here</a>.

You should get your own key, and change the values of clientId and clientSecret.

Also, you should add library(json-simple-1.1.1.jar) to the project to avoid error.
When you are using Spring Framework, you can do this by easily adding one dependency below.
<dependency>
    <groupId>com.googlecode.json-simple</groupId>
    <artifactId>json-simple</artifactId>
    <version>1.1.1</version>
</dependency>

Comments are what I used for debugging, so running the code with them un-commented might help you understand the code.

Function named accessSpecific is for searching more specific information.
There, you can choose either to use json or xml, but cannot use it at the same time.

Thank you very much! : D
Please enjoy!
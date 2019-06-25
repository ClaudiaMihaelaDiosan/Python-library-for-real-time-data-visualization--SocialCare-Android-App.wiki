25/06-19 - Today I am investigate what type of database can I include in the Android App. For now I think on the possibility of including it with Json.

https://www.androidtutorialpoint.com/networking/json-parsing-tutorial-android/

https://github.com/typicode/json-server

Try json with android:

Install json server: npm install -g json-server
Create a db.json file with some data : gedit db.json  

{
  "posts": [
    { "id": 1, "title": "json-server", "author": "typicode" }
  ],
  "comments": [
    { "id": 1, "body": "some comment", "postId": 1 }
  ],
  "profile": { "name": "typicode" }
}


Start JSON Server: json-server --watch db.json

go to:  go to http://localhost:3000/posts/1


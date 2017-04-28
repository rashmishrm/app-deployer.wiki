Welcome to the app-deployer wiki!

Track progress using Kanban Board: [Waffle](https://waffle.io/rashmishrm/app-deployer)


Changes pending in REST API: 

1) Rest api for getting project if GitHub url is given
2) Call app_deployer.sh from agent file after message is received on topic
3) Rest specs applied to all api's . After create, 201, header to return created id.
4) Proper message return.
5) Error Handling
6) Move all configuration type things to yml, property file. For e.g.: mysql connection parameters are currently in all the files. this should be centralized.
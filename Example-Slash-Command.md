# Example Slash Command
[relevant code](https://github.com/RocketChat/Rocket.Chat.Demo.App/blob/master/commands/ExampleCommand.ts) 

**Author**: [Duda Nogueira](http://github.com/dudanogueira/)

## Message Example
Run:
`/example message` you should get

![image](https://user-images.githubusercontent.com/1761174/207166188-8fc0c7e9-c9db-4b29-9950-c0a5138bd469.png)

## Notification Example
also, you can run:
`/example notification`

![image](https://user-images.githubusercontent.com/1761174/207168022-dd824bdf-71e7-4468-aa5e-9f046cfb2b07.png)

## What just hapenned?
Each installed app in Rocket.Chat will get it's own user, like on this example, **demo-app.bot**. If you don't set the sender of that notification or message, it will default to that user.

## Some good practices

Of course, writing `/example notification` is not practical, and with time, you will want a shortcuts for that. So we added already some aliases and a help content to make it explicit. It is always a good practice to guide your user on how to use your command. If, for instance, the user try a **non existent sub command**, for example, `/example asdasd` this is what will happen:

![image](https://user-images.githubusercontent.com/1761174/207172562-1639fc5e-f7c0-45da-8ba1-2016fb7fc7ac.png)



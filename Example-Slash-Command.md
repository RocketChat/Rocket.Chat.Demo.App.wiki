# About
**Objective**: Create `/example` command with sub command pattern best practices showing how to send a **Message** or **Notification** at the same channel the command was run or a **Direct Message** to the user that has run the command.

**Author**: [Duda Nogueira](http://github.com/dudanogueira/) 

[relevant code](https://github.com/RocketChat/Rocket.Chat.Demo.App/blob/master/commands/ExampleCommand.ts) 

# Message Example
Run:
`/example message` you should get

![image](https://user-images.githubusercontent.com/1761174/207166188-8fc0c7e9-c9db-4b29-9950-c0a5138bd469.png)

# Notification Example
also, you can run:
`/example notification`

![image](https://user-images.githubusercontent.com/1761174/207168022-dd824bdf-71e7-4468-aa5e-9f046cfb2b07.png)

# Direct Example
as a third option, you can run:
`/example direct`

![demo-app-direct](https://user-images.githubusercontent.com/1761174/207600086-a09de90e-e3a2-4bd4-b336-95894ae53620.png)

# What have just happened?
Each installed app in Rocket.Chat will get it's own user, like on this example, **demo-app.bot**. If you don't set the sender of that notification or message, it will default to that user.

Be aware that, in order to our **demo-app.bot** _send a message_ to a room, it must be added to that room, first.

We have executed the `/example` with a first argument. This argument defines what the app needs to do. Also, if you run the command without any argument, it will notice that and return the same content of the help sub command.

# Good practices

Of course, writing `/example notification` is not practical, and with time, you will want a shortcut for that. So we added already some aliases and a help content to make it explicit. It is always a good practice to guide your user on how to use your command. If, for instance, the user try a **non existent sub command**, for example, `/example asdasd` this is what will happen:

![image](https://user-images.githubusercontent.com/1761174/207600365-ee0b27f3-31ac-4453-8fbc-566b477e8213.png)

When creating commands, consider that not everybody like the `/slashcommand`. 

And that's ok :smiley: 

We can register an **Action Button** on certain contexts of Rocket.Chat (a room or message, for example) and open a **Modal or Contextual** bar with some interface elements.



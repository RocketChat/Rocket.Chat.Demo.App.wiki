# About
**Objective**: Register a `example_api` endpoint that, when receiving a payload, will output that to the #GENERAL channel. If there is no #GENERAL channel, it should return HTTP STATUS CODE 404.

**Author**: [Duda Nogueira](http://github.com/dudanogueira/) 

[relevant code](https://github.com/RocketChat/Rocket.Chat.Demo.App/blob/master/api/ExampleEndPoint.ts) 
# API Registration

We first need to register this API from the main App Class (`DemoAppApp`) method `extendConfiguration`:

```typescript

public async extendConfiguration(configuration: IConfigurationExtend) {
    // Providing API Endpoints
    await configuration.api.provideApi({
        visibility: ApiVisibility.PUBLIC,
        security: ApiSecurity.UNSECURE,
        endpoints: [new ExampleEndpoint(this)],
    });
```

# Consuming a registered API
Now that your API is registered, let's check it out. If you go to your App Page, under the tab details, you can already see it there:
![image](https://user-images.githubusercontent.com/1761174/207703683-1cd1c96f-c0e0-4a68-8224-1b4aa18c1da0.png)

Great! if you execute the curl command, this will happen:

```shell
curl -X POST http://localhost:3000/api/apps/public/67a4e34b-5c04-4c9c-9358-3d0fd217cefd/example_api
{"success":true,"messageId":"44sYZx3pSjpDpbZpY"}
```

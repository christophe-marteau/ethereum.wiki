In this tutorial, we will install and initialize a "meteor" environment with ethereum javascript libraries and create a basic "hello world". This "Hello World Dapp" will just print some ethereum info (API version, Client version, etc ...) and check if we can join the ethereum node or not.

> The ethereum javascript is under development and some informations are impossible to retrieve at the moment (undefined)

### Installing "meteor"
Before beginning to use the examples, you need to install "[meteor](https://www.meteor.com)".

To install "meteor", just executes this line as root (or with sudo)

<code bash>
curl https://install.meteor.com/ | sh
</code>

### Initializing a "meteor" environment
First, be sure that you have installed "[meteor](https://github.com/christophe-marteau/ethereum/wiki/Ethereum-Dapp-examples-and-tutorials#installing-meteor)".

For initializing a meteo environment, we execute the following command : 

``` bash
meteor create helloworld
```

You should have this output :

> helloworld: created.                          
>
> To run your new app:                          
>   cd helloworld                               
>   meteor

You can follow these instruction to see that your app is working : 

``` bash
cd helloworld
meteor
```

To see if everything is ok,  go to (http:localhost:3000) with your browser. You should see the following :

![Fisrt meteor app](https://github.com/christophe-marteau/ethereum/blob/master/wiki/Fisrt%20meteor%20app.png)

You have to add the ethereum javascript library to your meteor environment to continue : 

``` bash
cd helloworld
meteor add ethereum:js
```

You should have this output :

>                                              
>Changes to your project's package version selections:
>                                              
>3stack:bignumber  added, version 2.0.0        
>ethereum:js       added, version 0.1.0
>
>                                              
>ethereum:js: Ethereum JavaScript API, middleware to talk to a ethreum node over RPC

Congratulation, you are now ready to create your first ethereum "Hello World" Dapp !

### Creating a basic ethereum Dapp "hello world"

Here is the hello world : [helloworld-meteor](https://github.com/christophe-marteau/ethereum/tree/master/helloWorld-meteor)

To use it, you have to copy files ([helloworld.css](https://github.com/christophe-marteau/ethereum/blob/master/helloworld/helloworld.css), [helloworld.html](https://github.com/christophe-marteau/ethereum/blob/master/helloworld/helloworld.html), [helloworld.js](https://github.com/christophe-marteau/ethereum/blob/master/helloworld/helloworld.js) and [lib/settings.js](https://github.com/christophe-marteau/ethereum/blob/master/helloworld/lib/settings.js)) in your meteor environment and set the ethereum node address and port in the "lib/settings.js" file.

For example : 

``` javascript
nodeSettings = {
                 "host": "192.168.0.1", // Ethereum node json address
                 "port": "8080"         // Ethereum node json port
               }
```

In your browser, you should see one of the following things :

![Hello world Dapp - Offline state](https://github.com/christophe-marteau/ethereum/blob/master/wiki/hello%20world%20dapp%20offline.png)

![Hello world Dapp - Online state](https://github.com/christophe-marteau/ethereum/blob/master/wiki/hello%20world%20dapp%20online.png)
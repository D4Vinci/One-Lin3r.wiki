The first thing you need to know is any ".liner" file added in "Core/payloads" directory the framework will read it in the next launch or in the next database reload/refresh.

**An example of how the liner files should be can be [found here](https://github.com/D4Vinci/One-Lin3r/blob/master/Core/payloads/example).**

## Now let's say some details about this files:
**These files are made in config files shape so it has to have the main sections with the same name and consider the letters case in everywhere.**

### The first section [Info]
+ This section should have two variables (Author and Description)
  * **Author** is the name of the person added this liner and it will be displayed everywhere as you notice.
  * **Description** is a brief description of how the payload works without explaining a lot of details (As-Short-As-Possible).

### The second section [Payload]
+ This section is too important it will have two variables too (Type and Payload)
  * **Type** can carry one of these three values only because it will say to the framework how the payload should be formatted
     * **Reverser** Means this payload will take IP and port only from the user as a single input as you will see after a while and this will be used to connect to of course!
     * **Dropper** Means this payload will take a direct download URL from the user as a single input as you will see after a while.
     * **Other** Means this payload will not take any input from the user and the payload will be printed as it is .*(Or you can type anything and will be treated the same)*
  
  * **Payload** obviously will carry your payload or your one-liner but notice that if **Type** variable value is:
     * **Reverser** Then your payload should have {ip} in the place where the ip should be and {port} in the place where the port should be.
     * **Dropper** Then your payload should have an empty {} in the place where the URL should be.

**Now your liner file is ready to be used, you can place it in the folder you see it suits it the best or you can create a new folder and place it in but remember it should be inside payloads folder.**
**And if want to help me and add your name to the framework send me the liner file as a Pull Request and it will be added**
### Happy hunting and see you later ^^
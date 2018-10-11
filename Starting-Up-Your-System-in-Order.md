Follow the order:

1. Start server-distributed systems before you start their client applications . 
2. Start locators first.
3. Start cache servers before the rest of your processes .   
4. If your distributed system uses both persistent replicated and non-persistent replicated regions, you should start up all the persistent replicated members in parallel before starting the non-persistent regions. This way, persistent members will not delay their startup for other persistent members with later data.  
5. If you are running producer processes and consumer or event listener processes, start the consumers first. This ensures the consumers and listeners do not miss any notifications or updates.
6. If you are starting up your locators and peer members all at once, you can use the locator-wait-time property (in seconds) upon process start up.





reference:
https://geode.apache.org/docs/guide/12/configuring/running/starting_up_shutting_down.html 
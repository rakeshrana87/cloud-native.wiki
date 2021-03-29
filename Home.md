This project is for only a basic understanding of cloud-native applications. 
1. Implementation of keykloak for authentication and authorization of application. It will be embedded inside the spring boot. 
2. RBAC for authorizing users to use kubernetes objects.
3. Provide ui interface which will be a client side. That will be based on Angular.
4. Initially communication will be over http later it will be changed to https.
5. ingress will be used for external user.
6. inside cluster miccroservices can cummincate with each other.
7. Helm 3 package will be done for all the microservices.
8. Prometheus metrics will be integerated with apps present in same ns.
9. logshipper stack will be implementaed
10. Distributed tracing will done.
## angular ui --> keycloak 
keykloak --> angular ui 
angular ui --token--> springapp 
Display data on Angular UI.
rbac integeration in springboot springapp.
 
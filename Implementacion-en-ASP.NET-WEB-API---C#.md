# Api and WebHook Sender - TaxiCab-WebHooksApis.<br/>

The principal Api solution has three principal controllers:


### VehicleController: 
Save and Get the location of the vehicles and notify the current location to web hook receivers the current location, the methods are:<br/><br/>
•	GetCurrectLocation<br/>
•	UpdateLocation (Note that the notifications are send only to the VEHICLELOCATION recivers)   <br/><br/>


![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/vehiclenotify.PNG)


### AutenticationController: 
Manage the security of the API, the authentication type is forms, you can view this in the web.config, the methods are:<br/><br/>
•	Signin<br/>
•	SignOut<br/>


Note that the Api controllers have have forms authentication.<br/>

![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/webconfig.PNG)


Note that the Api controllers have security level.<br/>

![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/autorize.PNG)


### PannicButtonController: 

Notify the about some incident in the journey to web hook receivers.<br/>

Note that the notifications are send only to the PANICBUTTON recivers.<br/>


![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/panic.PNG)


# Dependency Injection and Data Access.<br/>

The solution use Unity for inject dependencies to the apis.

### Dependency Injection - Unity 

Note that the controller accept anyone implmentation of ITaxiCabVehicleRepository, then the  we can change for other type of repository that implment  ITaxiCabVehicleRepository inteface.<br/>

![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/dependecyinjection.PNG)



### Sql Repository

Note that the repository use local db connection, you can run the demo in local environment.

![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/conn.PNG)


### Unit test

The unit test are in the project TaxiCab-WebHooksApis.Tests.

![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/unitTets.PNG)

![](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/Imagenes/unittest2.PNG)




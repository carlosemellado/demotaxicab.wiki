
# Api and WebHook Sender - TaxiCab-WebHooksApis.<br/>

The principal api solution has three principal controllers:


### VehicleController: 
Save and Get the location of the vehicles and notify the current location to web hook receivers the current location, the methods are:<br/><br/>
•	GetCurrectLocation<br/>
•	UpdateLocation (Note that the notifications are send only to the VEHICLELOCATION recibers)   <br/><br/>


### AutenticationController: 
Manage the security of the API, the authentication type is forms, you can view this in the web.config, the methods are:<br/><br/>
•	Signin<br/>
•	SignOut<br/>


Note that the Api controllers have have forms authentication.<br/>
Note that the Api controllers have security level.<br/>


### PannicButtonController: 

Notify the about some incident in the journey to web hook receivers.<br/>

Note that the notifications are send only to the PANICBUTTON recibers.<br/>



# Dependency Injection and Data Access.<br/>

# Dependency Injection

# Data Access


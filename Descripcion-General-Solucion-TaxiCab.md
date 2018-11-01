Esta solución describe como resolver 2 aspectos de la aplicación Taxicab.<BR/><BR/>

1.- Actualización de la Ubicación de los Automóviles.<BR/>
2.- Notificar a los interesados en la ubicación de los Automóviles la ubicación del mismo.<BR/>

Para solucionar estos requerimientos se proponen 2 servicios llamados TaxiCab-WebHooksApis, TaxiCab-NotificationService, los cuales describiré a continuación.<BR/><BR/>

TaxiCab-WebHooksApis<BR/>
Es un web api y WebHook que permite:<BR/>
1.- recibir las ubicación de los automóviles.<BR/>
2.- Enara enviar notificaciones del cambio ubicación de un Automóvil a los webhooks receptores suscritos.<BR/>

TaxiCab-NotificationService.<BR/>
Es una webhook receptor que recibe las notificaciones del cambio de ubicación de un automóvil. <BR/>
<br/>
## # Diagrama de como esta implemtada la solucion.
<br/>
![TaxiCab](https://github.com/carlosemellado/demotaxicab/blob/master/TaxiCab-Client/TaxiCab.PNG)


<br/>1.- TaxiCab-NotificationService se suscribe  a TaxiCab-WebHooksApis
<br/>2.- TaxiCab-WebHooksApis recibe la actualización de la ubicación de los Vehiculos.
<br/>3.- TaxiCab-WebHooksApis notifica a todos los weekhook receptores suscritos.
<br/>4.-TaxiCab-NotificationService envía notificaciones a Amazon (No Imprentado).
<br/>6.- TaxyCab –VehicleDeriver se suscribe  al AWS SNS.
<br/>7.- TaxyCab –VehicleDeriver  recibe la notificaciones (No Implentado)


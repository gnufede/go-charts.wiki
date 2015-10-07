### Datos a mostrar
- Reservas
- Cuantas entradas están en proceso de compra.


- Visitas de la web?
- Aforo




### Redis

#### Espacio de claves

`Evento:id_evento:channel:id_channel:session:id_session`

Hasta aquí se respetaba la clave, y luego se iba sumando. Ej:

`Evento:id_evento:channel:id_channel:session:id_session:date:___`

Se pueden hacer consultas del tipo:

`Evento:id_evento:channel:id_channel:session:id_session:date:*`





##### Visitas
`Organizer:XXX:Event:XXX:Dates:2015-10-05:Visits`



##### Aforo

Aforo que hay disponible para un evento y una sesión (estático).

`Organizer:XXX:Event:XXX:Session:XXX:Zone:XXX:<capacity_total>`



Butacas ocupadas para una determinada zona

`Organizer:XXX:Event:XXX:Session:XXX:Zone:XXX:<capacity_occupated>`



Reservas

`Organizer:XXX:Event:XXX:Session:XXX:Zone:XXX:<capacity_reserved>`




##### Por tipo de ticket

`Evento:id_evento:channel:id_channel:session:id_session:TicketType:XXX:Date:XXX` `[hour:quantity]`

#### Total amount por evento
`Organizer:1:Event:1:TotalAmount`

### Total quantity por evento
`Organizer:1:Event:1:TotalQuantity`

#### Amount por canales/fechas
`Organizer:1:Event:1:Channel:1:Date:XXXX:TotalAmount`


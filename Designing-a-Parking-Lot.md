Problem 1: Simple parking lot with multiple gates and multiple spots.

Assumptions:
* Single entry / exit ticketing
* Parking rate is constant and is charged up to the nearest hour

Design:

Classes:
* Lot
+ _totalSpots_
+ _availableSpots_
+ **HandleEntry():Bool**
`if(availableSpots > 0)
   availableSpots--;
   return true;
return false;
`
+ **HandleExit():Bool**
`availableSpots++;
 return true;
`

* Gate
+ _lot:Lot_
+ **IssueTicket():Ticket**
`if(lot.HandleEntry())
   ticket = new Ticket();
   OpenGate();
   return ticket;
 else
`  return null;

+ **Exit(ticket:Ticket): Bool**
`
  charge = ticket.CalculateCharge();
  if(ProcessPayment(charge))
    OpenGate();
    lot.HandleExit();
    return true;
  return false;
`
+ **OpenGate()**
   

* Ticket
+ _Id_
+ _EntryTime_
+ _ExitTime_
+ _Lot_
+ **CalculateCharge**
`
  parkedTime = Now() - EntryTime;
  return parkedTime.CalculateHours() * lot.ParkingRate;
`
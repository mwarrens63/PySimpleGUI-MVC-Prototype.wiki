The architecture for the Reservations Demo System in shown in Figure 1.  The Model-View-Controller (MVC) architecture is implemented via three python modules:
* reservationsView.py,
* reservationsController.py, and
* reservationsModel.py.


***

![ReservationsDemoMVC png-1](https://user-images.githubusercontent.com/47991799/225977712-15902309-9f27-49f6-a01d-28be326a07a2.png)
**Figure 1:  Reservations Demo MVC Architecture**

***
![Screenshot from 2023-03-18 15-58-22](https://user-images.githubusercontent.com/47991799/226135417-c8a178c0-4430-4548-8ec2-a6f250ae9ebe.png)

_**Figure 2:  UML Diagram for Reservations System Python Modules and Their Associated Classes, Attributes, and Methods**_

***



The reservations View (GUI) is implemented in the reservationsView.py module via three Python classes that utilize the PySimpleGUI package.  The Python classes and corresponding windows are as follows:
* class ReservationsSystem -- The window for creating reservations (Figure 3),
* class ReservationsWindow -- The modal window for displaying and deleting reservations (Figure 4), and
* class ReservationsEditWindow -- The modal window for changing reservations (Figure 5).

***

![CreateReservationWindow](https://user-images.githubusercontent.com/47991799/225980451-40771ed0-29ae-497d-9052-a479d461fbb9.png)
 
_**Figure 3: Create Reservation Window**_

***


![DeleteEditReservation](https://user-images.githubusercontent.com/47991799/225980940-3bd83353-ca7f-4515-a805-801055648c25.png)

_**Figure 4:  Reservations Window**_

***

![EditReservationWindow](https://user-images.githubusercontent.com/47991799/225981309-a1507d1c-0871-4a87-bcc6-1d02933fa192.png)

_**Figure 5:  Edit Reservations Window**_

***

More text goes here ...











The business of shipping is a complicated one, can be complicated. A simple use case goes something like this: You want to send parcels from point A to point B. Often, A is you and B is your customer. You may want to know what it's going to cost you and maybe present that price to your customer. You put this into our system, which takes care of the nitty gritty of it, and you deliver or someone picks up the parcels for you.

If you're developing a webshop, some shipping information may be presented to the buyers whilst other shipping operations is performed backend by employees. Our API resources should provide you with everything you need for a complete freight solution in your webshop. 

Ordersystems, warehouse solutions, or anything else? What about a one-click solution? Many developers of such systems, has done this already, using our API resources. When you're done, you have access to 600+ carriers in your own system. That's alot better than 600 different API integrations...


### Suggested steps:

* Present a list of all shipping methods to let you or your customer select from.
  * [Transport Agreements]("TransportAgreements")

* Present a list of possible pickup-points/delivery-stores if the shipping product requires one. 

* Show the freight costs

* Create a consignment, providing the address of A and B, the selected shipping method and parcel information.

* Print the various labels and manifests that accompany the parcels

* When ready, mark the consignment as ready for transfer. The necessary information is sent to the carrier

* Depending on the carrier, product and the agreement you have, the packages will either be picked up by the carrier or brought to the carrier by you

* The consignment is now under way to point B. You may now track its progress all the way to point B.
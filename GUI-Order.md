## Order

The list of production orders is shown.

![order-show1](https://github.com/dlr-eoc/prosEO/assets/49555742/0f98a55c-a605-421b-8eb4-5d82f1806679)

There are some possibilities to select a subset of orders:
* _Name_: Enter the name or a simple name pattern for selection. The search is not case sensitive. In the pattern a '*' is accepted for any character list, e.g. '\*orbit\*' matches 'L2_orbits_3000-3002'.
* _State_: A multiple selection list to mark the desired states of orders.
* _Product_: A multiple selection list to mark the desired (output) products of orders.
* _Start time selection_. If only one field is entered the other is without limit.
  * _Start Time between_: The oldest start time.
  * _and_: The newest start time.

Pressing the `Show Orders` button activates the selection.

The selection of `+` in ![order-plus](https://github.com/dlr-eoc/prosEO/assets/49555742/5cf570f9-3637-48ac-89da-7be1c609dcec) opens the [order editor](https://github.com/dlr-eoc/prosEO/wiki/Creating-Orders-Manually-(Reprocessing)#creating-orders-manually-reprocessing) on a new empty order.

Now the orders are listed in a table. It is possible to select the sort direction for one of the columns **ID**, **Name** or **State**. Clicking on a column head activate/toggle sorting.

Clicking the ID or Name of a production order opens the [detailed view of this order](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Details#order-details).

The Product links reference and open the ['ProductClass'](https://github.com/dlr-eoc/prosEO/wiki/GUI-Product-Class#product-class) definition of selected output product.

**Job Step States** and **Finished Job Steps** monitor the job step states for running and finished orders (see [Running and Monitoring Processing Orders](https://github.com/dlr-eoc/prosEO/wiki/Running-and-Monitoring-Processing-Orders#running-and-monitoring-processing-orders) for details). 

![menu](https://github.com/dlr-eoc/prosEO/assets/49555742/46693357-4ce7-42cb-9a7a-fa93fe27e0ef) <span id="_ordermenu" class="anchor"></span>Open the order menu. Only the possible menu entries are active, the others are greyed. More details about entry actions are described in [Direct actions to manipulate a processing order](https://github.com/dlr-eoc/prosEO/wiki/Processing-Orders-and-prosEO-Production-Planning-Strategies#direct-actions-to-manipulate-a-processing-order).

![order-menu](https://github.com/dlr-eoc/prosEO/assets/49555742/6b52375b-11d3-480c-b468-447a5ac68a76)

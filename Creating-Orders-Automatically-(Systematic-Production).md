# Creating Orders Automatically (Systematic Production)

Currently no generic functionality to generate processing orders for Systematic Production automatically has been implemented in prosEO. The `OrderTemplate` class allows to create a kind of template for processing orders, and it is planned to have two ways to generate processing orders in a fully automated way:
- Whenever a product of a certain product class is ingested (data-driven order generation), or
- Whenever a certain point in time is reached (time-scheduled order generation).
For more details see [Order Template](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Template#product-archive) and [Trigger](https://github.com/dlr-eoc/prosEO/wiki/GUI-Trigger#product-archive).

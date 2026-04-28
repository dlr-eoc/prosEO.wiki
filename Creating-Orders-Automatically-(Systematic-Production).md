# Creating Orders Automatically (Systematic Production)

Since prosEO Version 2.1.0 the generation of processing orders for Systematic Production automatically is implemented. 
It use [[Order Templates](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Template#product-archive)](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Template#product-archive)  to create new processing orders. In a template all necessary parameter of an order are defined.
There are different ways defined as  [[Trigger](https://github.com/dlr-eoc/prosEO/wiki/GUI-Trigger#product-archive)](https://github.com/dlr-eoc/prosEO/wiki/GUI-Trigger#product-archive) to create a new order automatically:
- **Calendar:** A cron-style trigger, which is tied to specific times of day/week/month.
- **DataDriven:** A trigger that fires upon ingestion of a product fulfilling certain criteria (match of product class, file class (if set) and/or processing mode (if set); trigger events may be sent by the Ingestor or by Monitors for non-prosEO pickup points (local or remote);
- **Datatake:** Trigger to create a processing order for an expected datatake (not completely implemented yet).
- **Orbit:** Trigger for the generation of processing orders per spacecraft orbit
- **TimeInterval:** A trigger that fires in certain time intervals.
Find more detailed information in the description of  [[Order Template](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Template#product-archive)](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Template#product-archive) and [[Trigger](https://github.com/dlr-eoc/prosEO/wiki/GUI-Trigger#product-archive)](https://github.com/dlr-eoc/prosEO/wiki/GUI-Trigger#product-archive).
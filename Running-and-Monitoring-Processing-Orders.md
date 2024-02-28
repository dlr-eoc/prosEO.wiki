# Running and Monitoring Processing Orders

## Running

Processing orders in state INITIAL (created [manually](https://github.com/dlr-eoc/prosEO/wiki/Creating-Orders-Manually-(Reprocessing)) or [automatically](https://github.com/dlr-eoc/prosEO/wiki/Creating-Orders-Automatically-(Systematic-Production))) have to be started by operator. This could be done in the [GUI](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order#order) or in the [CLI](https://github.com/dlr-eoc/prosEO/wiki/prosEO-CLI-1_Intro#managing-proseo-orders-and-jobs). Both possibilities follow the [Direct actions to manipulate a processing order](https://github.com/dlr-eoc/prosEO/wiki/Processing-Orders-and-prosEO-Production-Planning-Strategies#direct-actions-to-manipulate-a-processing-order).

On-demand processing orders (ODIP) are started automatically by the ODIP service.

## Monitoring

### GUI

In the GUI a basic monitoring is implemented.

#### Dashboard

The [Dashboard](https://github.com/dlr-eoc/prosEO/wiki/GUI-Dashboard#dashboard)  shows the last failed and the last successful completed job steps.

#### Order

In the [Order View](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order#order) and in the [Order Details View](https://github.com/dlr-eoc/prosEO/wiki/GUI-Order-Details#order-details) the current state of job steps and the percentage of finished jo steps is shown.

![mon1](https://github.com/dlr-eoc/prosEO/assets/49555742/548c47a4-de09-4240-8c7c-fae80e09e76a)

![mon2](https://github.com/dlr-eoc/prosEO/assets/49555742/c665eac6-0d88-4bb7-9d5b-b6e1b6031036)

The different existing states of job steps contained in a processing order is shown. The meaning of the bubbles from left to right is (also shown during mouse over a bubble):
* READY ![green](https://github.com/dlr-eoc/prosEO/assets/49555742/1c25c60e-8163-4499-a9fa-e0614e35678f)
* WAITING_INPUT ![yellow](https://github.com/dlr-eoc/prosEO/assets/49555742/7bf988d4-48ed-43d3-bfe9-44cef1ddcf88)
* RUNNING ![green](https://github.com/dlr-eoc/prosEO/assets/49555742/1c25c60e-8163-4499-a9fa-e0614e35678f)
* FAILED ![red](https://github.com/dlr-eoc/prosEO/assets/49555742/175917f9-0098-4d33-a96a-c1159f7cbd15)
* COMPLETED ![blue](https://github.com/dlr-eoc/prosEO/assets/49555742/5bba3ea5-36b0-4853-814e-83dcd7be953f)

If a jo step state doesn't exist in the processing order it is shown in ![grey](https://github.com/dlr-eoc/prosEO/assets/49555742/d299a0b1-08ce-4743-bdf8-5ecef744fd47)

In the next row the percentage of running and finished job steps is shown:
* RUNNING ![green](https://github.com/dlr-eoc/prosEO/assets/49555742/1c25c60e-8163-4499-a9fa-e0614e35678f)
* COMPLETED ![blue](https://github.com/dlr-eoc/prosEO/assets/49555742/5bba3ea5-36b0-4853-814e-83dcd7be953f)
* FAILED ![red](https://github.com/dlr-eoc/prosEO/assets/49555742/175917f9-0098-4d33-a96a-c1159f7cbd15)


### Grafana

More information is available in the grafana application (tbd). It contains these parts as shown in the image below:
* The availability of internal and external services
* The number of processing orders 
* The number of created products

![grafana](https://github.com/dlr-eoc/prosEO/assets/49555742/2a097e28-e056-4f28-97e4-3e7a0d8901a2)

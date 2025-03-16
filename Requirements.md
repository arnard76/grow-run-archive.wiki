a grow run can include any of the following:

* name
* location (CRUD)
* timezones for datetimes (hidden)
    * default: 
       * if GR has location: use GR local timezone
       * else use the user local timezone ✅
* start & end datetimes (RUD)
* durationR
  calculated from start & end date time

## harvests
   * harvestCRU
      * \# of leaves harvested
      * weight of harvest in grams
      * datetime of harvest
      * harvest summaryR

   * total weight harvested in grams
   * total # of leaves harvested
   * average weight of a leaf in grams

## environmental conditions

conditions added so far

air temperature °C

water temperature in °C

water level in mm

a grow conditionCRU 

datetime

value

## resources used while growing

resources listCRUD

cost of X amount of resource

add resource usageCRUD

which resource was used?

how much was used?
when was the resource used in the grow run? 
   * could be single time like seeds or duration like electricity


# Collect

The collect process is represented as the figure below.

[[https://raw.githubusercontent.com/wiki/ClubCedille/cynergie/img/collect.png|alt=Collect]]

The purpose is to be able to bind any physical measure collected by a measurement unit to a DB. The collect would pass through an adapter that would connect the measurement unit to the Data API. The adapter will get his configuration from the Catalog API.

The adapter has 4 responsibilities:
* get/read data from the measurement unit
* convert the data in the domain and/or SI unit
* talk with the Catalog API to obtain authorization tokens
* feed the Data API

A Data entry shouldn't contains generic metadata, Catalog is dedicated to that kind of data. Data inside DB should look like: `TIME ; CATALOG_ITEM_ID ; VALUE`
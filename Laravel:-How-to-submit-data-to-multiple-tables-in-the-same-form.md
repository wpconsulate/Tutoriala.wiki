I have 2 tables: listings and listings_specifications

**Listings table**
* id 
* type
* status
* location
* specifications_id 

**Listings_specifications table**
* id
* listing_id
* swimming_pool
* water_well

I need to select the specifications (checkboxes) on the same form with which I add a listing. I have created all the forms, views, models, controllers but I think I got some logic wrong.

**Listing.php model**



**Specification.php model**

`protected $table = 'listings_specifications';`
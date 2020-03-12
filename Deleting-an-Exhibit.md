### Prerequisites

Start up rails console.  Swap out production with the environment you are working in (i.e. development, integration, staging, production)

```
$ bundle exec rails c production
```

Load the cleanup scripts.

```
> load 'scripts/exhibit_service.rb'
> load 'scripts/thumbnail_service.rb'
> load 'scripts/featured_image_delete_service.rb'
> load 'scripts/resource_delete_service.rb'
```

### Process for deleting an exhibit.

#### See what database objects are associated with the exhibit

In rails console...

* Explore whether it is safe to delete the exhibit.

```
ExhibitService.database_entries _ID_  # replace _ID_ with exhibit id number
```

Is it ok to delete?
* look for any ALT resources or ALT sidecars
* ok to delete with ALT sidecars, but not with ALT resources
* maybe should explore both further before deciding to delete

#### Delete the exhibit through the app

In application...
* navigate to exhibit dashboard → General → Delete Exhibit → Delete this exhibit → OK

#### Delete remaining related database object

Resources are NOT deleted by the exhibit delete process through the UI.  

In rails console...

* Look for resources and related database objects.
```
ExhibitService.database_entries _ID_  # replace _ID_ with exhibit id number
```
 
* Confirm only resources and related featured images are listed.

```
ids = ResourceDeleteService.find_resources_for_exhibit(exhibit: _ID_)  # replace _ID_ with exhibit id number
ResourceDeleteService.delete_resources(ids)
```
 
Safe to delete if...
* resource has no other related objects
* resource has only a featured image that has no ALT resources
* resource with ALT sidecars -- most likely ok to delete but perhaps need to explore further
 
#### Run exhibit check again to be sure everything was deleted

```
ExhibitService.database_entries _ID_  # replace _ID_ with exhibit id number
``` 

Confirm there are no database entries related to the exhibit

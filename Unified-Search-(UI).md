## [Home](https://github.com/melvrickgoh/is415/wiki/)
## Category Search Flowthrough

1. Client: Makes a unified category (our own terminology) search 
    1. Accesses the required google terminology for google search
        1. Fire data request to google
    1. Accesses required terminology for foursquare
        1. Fire data request to foursquare
    1. **Unified callback function** receives data and renders them (don't need to clean and check at this point in time)

## Data Prep To Do:
Foursquare has their own [category listing](https://developer.foursquare.com/categorytree). Google Places also has their own categorization list. The objective is to unify these categorization.

1. Foursquare: Our own category listing currently: [link](http://spatia.herokuapp.com/api/foursquare/custom_categories)
```
    //array for typeahead
    //this array is fed to typeahead on the frontend. the text is a key for the hash containing 
    //the ids and icons for accessing UI and API call for category search (to our backend)
    [
    "Arts & Entertainment",
    "Arts & Entertainment: Aquarium",
    "Arts & Entertainment: Arcade",
    "Arts & Entertainment: Art Gallery",
    "Arts & Entertainment: Bowling Alley",
    "Arts & Entertainment: Casino",
    "Arts & Entertainment: Circus"

    ...

    ]
    //hash for mapping to id
    {
        "Arts & Entertainment: Aquarium":{ 
            "id":"4fceea171983d5d06c3e9823",
            "name":"Aquarium",
            "pluralName":"Aquariums",
            "shortName":"Aquarium",
            "icon":{
                "prefix":"https://ss3.4sqi.net/img/categories_v2/arts_entertainment/aquarium_",
                "suffix":".png"
            }
        }
    }
```
1. Google Category Listing: Our own.
    1. Google search currently uses their JS SDK operating on the frontend. When aggregating and combining data, we need to feed the google and foursquare data together into the backend for combining. Caching will help speed up data response.
```
    [
        "accounting",
        "airport",
        "amusement_park",
        "aquarium"
    
        ...

    ]
```

# Frontend Routes

SoloBnB is a single page application organized like so:

* ```Root```
  * ```App```
    * ```NavBar```
    * ```Main``` 
    * ```Footer```

The following routes, defined in ```App```, will render components between ```NavBar``` and ```Footer```.

* ```/```
   * ```Splash```
* ```/login```
   * ```SessionForm```
* ```/listings```
   * ```ListingsIndex```
     * ```ListingIndexItem```
     * ```Map```
* ```/listings/new```
   * ```CreateListingForm```
* ```/listings/:listingId```
   * ```ListingShow```
      * ```ListingPhotos```
         * ```ListingPhotoItem```
      * ```ListingInfo```
         * ```Amenities```
           * ```AmenitiesItem```
      * ```Map```
      * ```CreateBookingForm```
      * ```ListingAvailability```
      * ```ReviewIndex```
         * ```CreateReviewForm```
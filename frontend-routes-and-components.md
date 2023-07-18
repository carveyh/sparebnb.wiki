# Frontend Routes and Components

+ `/`
	<!-- Intro video modal if not logged in -->
	+ `Splash`
	<!-- Home page is a CURATED listings page -->
	+ `ListingsInfiniteScroll`
<!-- Following two routes are aliases to same signin/login modal -->
+ `/signup_login`
	+ `SessionForm`
+ `/login`
	+ `SessionForm`
+ `/users/show/:userId`
	+ `ProfileSnapshotComponent`
	+ `IdentityConfirmationComponent`
	+ `AboutMeComponent`
	+ `GuestReviewIndex`
	+ `ListingsIndex`
+ `/listings/:listingId`
	+ `ListingPhotoIndex`
	+ `ListingDetailsIndex`
	+ `ListingQuickAvailabilityForm`
	+ `ListingCalendarForm`
	+ `ListingReviewIndex`
	+ `ListingMapComponent`
	+ `ListingHostDetails`
	+ `ListingTechnicalDetailsComponent`
+ `/host/`
	+ `NewListingComponent`
	<!-- Not sure how exactly this will look like yet... -->
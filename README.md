# PROPERTY EXCHANGE — The Home Team

This package contains the animated PROPERTY EXCHANGE website preview.

## Open the website
Open `index.html` in a modern browser. The page is designed to run as a static front-end website.

## Package contents
- `index.html` — complete animated website preview, including its styles and scripts.
- `assets/property-exchange-brand-image.jpg` — supplied brand image, included for future reuse.

## Notes
- The current preview includes front-end interactions such as property filtering, favourites, comparison, animated sections and responsive navigation.
- Property listings and their displayed details are currently defined in the JavaScript inside `index.html`. Update that data when the company confirms the final listings.
- Some demonstration property photography and web fonts load from external services, so an internet connection is needed for those remote resources.
- This is a front-end package. It does not yet include a content-management dashboard, database, enquiry backend or deployment configuration.
- The live company domain should only be connected after the design and content have been approved.

Brand direction: retain PROPERTY EXCHANGE's royal blue and bright yellow identity, with the slogan “THE HOME TEAM”.


## Listing data correction
Residential counts displayed: Zimre Park (4 bedrooms), Tynwald/Falcon Park (4 bedrooms), Knowe Phase 3 structure (3 bedrooms), and Adylinn Flatlet (3 bedrooms, 2 bathrooms). Glenorah is a house, but its source listing does not publish a bedroom count; the website asks visitors to confirm with the agent rather than inventing one. Land-only listings do not show bedroom counts.

The supplied property photographs are referenced by their original filenames in the relevant property galleries. The original photo folders and filenames are retained.


## Property photographs and listing details
The supplied original photographs are stored under `assets/properties/<listing-id>/`.
Each listing uses the first available photograph as its card/hero image and exposes the remaining photographs in its detail gallery. Duplicate files within the same property folder were not copied twice.
The supplied `info` screenshots are retained under `assets/property-info-reference/` for reference. Property descriptions, measurements, bedrooms, bathrooms and amenities shown in the detail modal were transcribed from those screenshots. Missing values are labelled “Not stated”; source units such as `sqft` have been retained rather than silently converted.

## December 2026 implementation notes
- The contact information remains in its own dark-blue top strip.
- The yellow header now centers the existing logo and places a hamburger control beneath it. The five navigation destinations are inside the menu.
- The existing yellow footer and its contact, navigation, services and consultant content have been retained.
- Property catalogue cards now show one static photograph; card-level slide arrows and automatic movement have been removed.
- The selected-property detail gallery now has automatic rotation, previous/next arrows, a photograph counter, thumbnail selection and touch-swipe navigation. Automatic rotation runs only while the detail modal is open.
- Existing property listing data, filenames, directory structure, favourites, comparison, filters and WhatsApp enquiry code have been retained.

## Image optimisation status
The 27 property photographs in this package total approximately 18.46 MB, matching the original-size figure in the handover. The previously reported 10.23 MB optimised set is not present in this ZIP. No optimised images have been substituted, and all supplied image filenames have been preserved.

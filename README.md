# Property Exchange website

Static website for Property Exchange. Deploy the contents of this folder to Netlify.

## Main pages
- `index.html` — homepage, property catalogue, search, property details, mortgage calculator, FAQs, projects, show days and insights.
- `property-sales.html`
- `property-management.html`
- `property-valuations.html`
- `project-management.html`
- `auctioneering.html`
- `consultants.html`
- `consultancy-details.html`

## Project notes
- All seven original property listings and their local photographs are retained unchanged from the supplied previous ZIP.
- An eighth catalogue entry is included and clearly labelled as a 360° virtual-tour demonstration only; it is not an advertised property.
- The homepage hero slideshow uses remote Unsplash image URLs; an internet connection is required for those slideshow images.
- Location autocomplete suggests Zimbabwean cities, towns and suburbs; live availability counts are calculated from the actual property catalogue (excluding the demonstration entry).
- The consultant page displays only Simbarashe Honyerwa (Principal Agent) and Ryan Mutsa Honyerwa (Sales Representative), using the supplied contact details.
- Portfolio figures of 31 commercial and 73 residential properties since February 2006 were confirmed by the client.
- This is a static website; it does not include a content-management or admin dashboard.

## 360-degree virtual tour demonstration
All seven live listings include a 360° View control. Until listing-specific panoramas are supplied, those controls open a full-screen "360° tour coming soon" state. The eighth catalogue entry is clearly labelled as a demonstration and opens a full-screen interactive Pannellum 360° panorama walkthrough with Exterior and Interior tabs, room selectors, clickable scene hotspots for moving between the sample exterior and two interior viewing positions, smooth scene transitions, drag-to-look controls, zoom and an X close button. The viewer overlay is explicitly kept fixed above the page so the tour opens over the website rather than appearing in the document flow.

Important distinction: this is an interactive 360° panoramic walkthrough, not a navigable 3D house model with generated walls, floors or geometry. The current demonstration uses three genuine sample panoramic images (one exterior viewpoint and two interior viewpoints). A true 3D model or the ability to walk around multiple exterior positions requires a supplied 3D model (such as GLB/GLTF) or additional 360° captures from those positions. The demonstration images are illustrative third-party reference images and are not Property Exchange properties:
- Small empty house interior panorama by Greg Zaal via Poly Haven, CC0: https://commons.wikimedia.org/wiki/File:Small_empty_house_%E2%80%93_Panorama_(Greg_Zaal_via_Poly_Haven).jpg
- Room panorama by Aleksey Chalabyan (Xelgen), CC BY-SA 4.0: https://commons.wikimedia.org/wiki/File:360_panorama_-_Room_in_Hovhannes_Tumanyan_house_museum_in_Dsegh_2.jpg
- Outdoor panorama by Dennis Sylvester Hurd, CC BY 2.0: https://commons.wikimedia.org/wiki/File:360%C2%B0photo.jpg

The tour uses Pannellum 2.5.6 from jsDelivr and Wikimedia Commons image hosting, so the demonstration tour requires an internet connection. Replace these sample panorama URLs with each property's own equirectangular 360° captures when available.

## Latest repairs
- Fixed the fixed-position overlay stacking conflict: a broad body-child watermark rule had overridden `position: fixed` on the virtual-tour overlay. The tour now remains fixed above the website content.
- Real listings open a dedicated full-screen coming-soon screen with the Property Exchange watermark behind the message.
- The demonstration uses a multi-scene Pannellum configuration with exterior/interior tabs, room-to-room hotspots and smooth transitions.
- The Pannellum viewer and sample panorama images are loaded from external sources, so the demonstration requires an internet connection.
- Fixed an unescaped apostrophe in the earlier 360° tour fallback message, which had prevented the main application script from executing.
- Added the same subtle fixed Property Exchange watermark treatment to the standalone company-information and service pages.

This is a small machanical web that is formed in South Africa in pretoria West. It also sells auto parts .Customers can browse parts , get an instant quote send a message and find the work shop on the map
index page: tHis will show service cstegoies,popular parts
about page: Who we are
product.html: where you can search part cateloge 
Department for Environment, Food and Rural Affairs, 2007. Sustainable development: the bigger picture. [video online] Available at: https://www.youtube.com/watch?v=HGTJBPNC-Gw [Accessed 10 November 2026].

Programming with Mosh, 2021. HTML Tutorial for Beginners: HTML Crash Course. [video online] Available at: https://www.youtube.com/watch?v=qz0aGYrrlhU [Accessed 10 November 2026].

Bro Code, 2021. Learn HTML in 1 hour. [video online] Available at: https://www.youtube.com/watch?v=HD13eq_Pmp8 [Accessed 10 November 2026].

Bro Code, 2021. Learn CSS in 1 hour. [video online] Available at: https://www.youtube.com/watch?v=wRNinF7YQqQ [Accessed 10 November 2026].

freeCodeCamp.org, 2018. Learn JavaScript - Full Course for Beginners. [video online] Available at: https://www.youtube.com/watch?v=PkZNo7MFNFg [Accessed 10 November 2026].

Bro Code, 2024. JavaScript Full Course for free. [video online] Available at: https://www.youtube.com/watch?v=lfmg-EJ8gm4 [Accessed 10 November 2026].

coding wing, 2025. How to Build a Professional Car Repair Website from Scratch | HTML, CSS & JavaScript Tutorial. [video online] Available at: https://www.youtube.com/watch?v=tkdt-QttVCg [Accessed 10 November 2026].


AutoRMI – Auto Spare Parts and Workshop Website
1. Project Overview
AutoRMI is a website for an automotive spare-parts and mechanical workshop based in Pretoria West, South Africa. The website is intended to help customers learn about the workshop, browse car-parts categories, view photographs, submit parts enquiries, and find the workshop.
2. Project Objectives
The main objectives of the website are to:
- Introduce AutoRMI and explain its services.
- Display different categories of automotive spare parts.
- Allow visitors to search and filter the parts catalogue.
- Display workshop and car-parts photographs in a gallery.
- Allow customers to send a general message or parts enquiry.
- Help visitors find the workshop using the contact page and map.
3. Website Pages
Page	Description
index.html	Homepage. Introduces AutoRMI and displays service categories, popular parts and other website information.
About.html	Provides information about AutoRMI, the workshop and its services.
products.html	Provides the car-parts catalogue interface, including search and filter controls.
gallery.html	Displays workshop and car-parts photographs. Images can be opened in a larger lightbox viewer.
enquiry.html	Contains a form for customers who want to enquire about a part or service and request a quote.
contact.html	Displays contact information, a contact form and a map section for finding the workshop.
404.html	A page-not-found page displayed when a visitor reaches an unavailable page.


4. Technologies Used
The project uses:
- HTML5 – provides the structure and content of the website.
- CSS3 – controls the layout, colours, typography, responsive styling and animations.
- JavaScript – adds interactive behaviour to the website.
- Bootstrap 5.3.3 – provides layout and interface components.
- jQuery 3.7.1 – supports JavaScript interactions.
- Slick Carousel 1.8.1 – used for the partner-logo slider on the homepage.
- Font Awesome 6.7.2 – provides icons.
- Leaflet 1.9.4 – used for the interactive map on the contact page.
- Google Fonts – loads the Exo 2 and Inter typefaces.
The external libraries are referenced through CDN links in the HTML pages. An internet connection is therefore needed for those CDN resources to load.
5. Project Files and Folders
The main files in the supplied project ZIP are:
AutoRMI-main/
├── 404.html
├── About.html
├── contact.html
├── enquiry.html
├── gallery.html
├── index.html
├── products.html
├── script.js
├── style.css
└── README.md
Important supporting folders
The HTML pages also refer to image files inside an images/ folder. The homepage, gallery and CSS refer to paths such as:
images/
├── autormi-logo.jpg
├── auto-spare-parts-workshop-pretoria.jpg
├── mechanical-car-parts.jpg
├── electrical-car-parts.jpg
├── car-body-panel-parts.jpg
├── car-glass-parts.jpg
├── car-trim-parts.jpg
└── other-car-accessories.jpg
These are examples of image filenames referenced by the website. Make sure the actual files are placed in the images folder and that their names and file extensions match the paths in the code.

Some pages also reference JavaScript files in a js/ folder, including:
js/
├── products-data.js
├── products.js
├── forms.js
├── enquiry.js
├── contact.js
└── map.js
Note about the supplied ZIP: The ZIP provided for preparing this README contains the main HTML files, style.css and script.js, but does not include the images/ or js/ folders shown above. The HTML pages refer to those folders, so add the required image and JavaScript files before expecting all referenced features to work. Do not create empty files as substitutes for the missing scripts; use the correct project versions.
6. How to Open the Project
1. Download and extract AutoRMI-main.zip.
2. Open Visual Studio Code.
3. Select File → Open Folder.
4. Choose the extracted AutoRMI-main folder.
5. Check that the required images/ and js/ folders and their files are present.
6. Open index.html in a browser. You can use a local development server extension, such as Live Server, to preview the website while editing.
This is a static HTML, CSS and JavaScript website. The supplied files do not include a Node.js package configuration or installation script.
7. How to Add or Replace Images
1. Create an images folder in the main project folder if it does not already exist.
2. Copy the picture into that folder.
3. Give the picture a clear filename, for example car-engine.jpg.
4. Open the relevant HTML or CSS file.
5. Update the image path to match the filename.
Example in HTML:
<img src="images/car-engine.jpg"
     alt="Car engine"
     width="400"
     height="300">
Example in CSS:
.home-about-sec {
    background-image: url('images/about-background.jpg');
    background-size: cover;
    background-position: center;
}
For a gallery item that opens a larger image, the link and thumbnail should use the same image path:
<a href="images/car-engine.jpg" data-lightbox>
    <img src="images/car-engine.jpg" alt="Car engine">
</a>
Use descriptive alt text so that visitors using screen readers can understand the image.
8. Main JavaScript Features
The supplied script.js file contains shared behaviour used across the website, including:
- Updating the displayed copyright year.
- Adding a shadow to the header when the page is scrolled.
- Showing a back-to-top button after scrolling.
- Smooth scrolling to sections on the same page.
- Initialising the Slick partner-logo carousel when the required library and carousel element are available.
- Revealing elements as they enter the visible part of the page.
- Opening gallery images in a lightbox viewer, with previous/next controls, keyboard controls and touch swipe support.
Other page-specific features are referenced by the HTML through scripts in the js/ folder. Those files were not present in the supplied ZIP.
9. Testing Checklist
Before presenting or publishing the website, check the following:
- [ ] The homepage opens without missing-file errors.
- [ ] The navigation links open the correct pages.
- [ ] The logo and all page images display correctly.
- [ ] The homepage carousel works where configured.
- [ ] The product search and filters work.
- [ ] Gallery thumbnails open in the lightbox.
- [ ] The enquiry form behaves as expected.
- [ ] The contact form behaves as expected.
- [ ] The contact-page map loads and shows the correct workshop location.
- [ ] The website is usable on desktop, tablet and mobile screen sizes.
- [ ] All external links and contact details are correct.
- [ ] The deployed website URLs replace any placeholder URLs such as YOUR-DEPLOYED-SITE.netlify.app.
10. Deployment
The project can be hosted as a static website on a service that supports HTML, CSS and JavaScript files. Before deployment:
1. Make sure all required image and JavaScript files are included.
2. Check that file and folder names match the paths used in the code. Remember that hosting services may treat uppercase and lowercase filenames as different names.
3. Replace placeholder deployed-site URLs in the HTML with the real website address.
4. Test all pages and interactive features on the hosted website.
11. Credits and External Resources
The project references third-party libraries and services, including Bootstrap, jQuery, Slick Carousel, Font Awesome, Leaflet and Google Fonts. Refer to their respective websites for documentation and licence information.

The original project README also lists learning resources used during development. Keep those references if they are required for your coursework or project submission.
Project: AutoRMI
Website type: Automotive spare-parts and mechanical workshop website
Location described by the project: Pretoria West, South Africa

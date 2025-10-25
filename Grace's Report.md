# CONTRIBUTIONS REPORT - Grace Silva Duarte
Repository: [Udayam AI Labs](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io)
Period: [August 20 - Today]
Generated Date: [25 / 10 / 2025]

| Metric | Total |
|---------|-------:|
| Total commits | 147 |
| Pull Requests  | 22 |
| Added Lines | 9445 |
| Deleted Lines | 6539 |
| First commit | August 20|
| Last commit | October 20 |


## Developed Functionalities:
- [1. Navbar Overflow and Team Section Redesign](#1-navbar-overflow-and-team-section-redesign)
- [2. Section Partners](#2-partners-section-redesign)
- [3. Go Up Button Function](#3-go-up-button-function-and-custom-scrollbar)
- [4. Website Favicons](#4-website-favicons)
- [5. Services icons, stempedia logo and contact icons fixed](#5-services-icons-stempedia-logo-and-contact-icons-fixed)
- [6. Footer Redesign & Contact Section](#6-footer-redesign-and-contact-section)
- [7. ChatBot UI Redesign](#7-chatbot-redesign)
- [8. Contact Form Debugging](#8-contact-form-debugging)
- [9. About Page](#9-about-page)
- [10. Partners Slider](#10-new-partners-section)
- [11. Download Brochure](#11-download-brochure)
- [12. Photo Gallery and Hero CTA Buttons](#12-photo-gallery-and-hero-cta-buttons)
- [13. Services Cards Redesign and Results](#13-services-cards)
- [14. Book a Demo Form](#14-book-a-demo-form)
- [15. Forms Redesign](#15-forms-redesign)

#### 1. Navbar Overflow and Team Section Redesign
[Commit 0109244](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/0109244976aa2fcbf7f546491ec00522c230b062)
##### "Navbar Overflow Fixed" 
  - Date: August 20 
  - Files chaged: 3
  - Changes: +97 lines, -40 lines
  - Commits: 2
  - Pr #: 1
    | Issue ❌ | Correction ✅ |    
    |---------|-------|
    | The links in the navigation bar overflowed on mobile devices, lacked padding, and did not obey the width of their parent container.| Thanks to the fact that the navigation bar elements were inside a flex container, it was possible to adjust the padding values. Likewise, the margin of the links that generated extra space in mobile views was eliminated. |
    | Team members were displayed in a vertically oriented container, which was not in line with design trends. Internal elements such as photographs and names constantly overflowed at resolutions lower than 998px. | A new container with a horizontal layout was created to store the cards for each team member, and it is coded for automatic alignment when new members are added. Furthermore, the layout of the internal elements was modified to a flex behavior; they previously had the native “block” behavior, which caused them to appear misaligned. |
  [Go to Index](#developed-functionalities)

#### 2. Partners Section Redesign 
[Commit 8d14396](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/8d143969eb807f4b3176231d1b197d619234a8f1)
##### "Graces adjustments team and section partners" 
  - Date: August 21 
  - Files chaged: 2
  - Changes: +479 lines, -194 lines
  - Commits: 3
  - Pr #: 5
    | Issue ❌ | Correction ✅ |    
    |---------|-------|
    | The cards for each team member were overflowing, especially the photograph and social media icons. The correction of sizes and layout of the elements now responds satisfactorily on small devices.| The attributes of a flex container were applied and the alignment was corrected. Links to available contact methods were added. |
    | Partners organisations were displayed in a vertically oriented container, which was not in line with design trends. | A new container with a horizontal layout was created to store the cards for each partner, and it is coded for automatic alignment when new photos are added. Furthermore, the layout of the internal elements was modified to a flex behavior; they previously had the native “block” behavior, which caused them to appear misaligned. |
  [Go to Index](#developed-functionalities)

#### 3. Go Up Button Function and Custom Scrollbar
[Commit ce6ec5b](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/ce6ec5be00b2dc68dc120b580da8fc86ea20a06a)
##### "Scrollbar and go up button" 
  - Date: August 23 
  - Files chaged: 1
  - Changes: +127 lines, -0 lines
  - Commits: 2
  - Pr #: 8
    | Issue ❌ | Correction ✅ |    
    |---------|-------|
    | The website had a vertical navigation bar with default styles, which did not highlight the new colors of the site.| Styles were added in line with the site's design and colors, creating a sense of space and smooth navigation. Styles were also conditioned for the Firefox browser, achieving a better aesthetic result despite its limitations. |
    | The site contained abundant elements, which forced users to scroll up too much if they needed to return to the links at the top. | A new element called “up button” is added, which, thanks to a function in js, smoothly returns to the top of the site. |
  [Go to Index](#developed-functionalities)

#### 4. Website Favicons
[Commit 450172e](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/450172eae5afe990b6a86284a5e02dd84a370930)
##### "Favicons added" 
  - Date: August 23 
  - Files chaged: 8
  - Changes: +33 lines, -0 lines
  - Commits: 2
  - Pr #: 18
    | Issue ❌ | Correction ✅ |    
    |---------|-------|
    | The site has been structured into folders, allowing you to work in order and on separate files.The pages had the default icon for HTML files, which meant that the design lacked identity.| New icons were generated from the website logo using the online tool: https://realfavicongenerator.net/, which allows images to be generated in small resolutions for different devices. The resulting icons were placed in the headers of the HTML files. 
  [Go to Index](#developed-functionalities)

#### 5. Services icons, Stempedia logo and contact icons fixed
[Commit 156167a](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/156167a3f259edc97c469db4c7c699a014ef2ff1)
##### "Graces adjustments" 
  - Date: August 24 
  - Files chaged: 2
  - Changes: +45 lines, -37 lines
  - Commits: 2
  - Pr #: 21
    | Issue ❌ | Correction ✅ |    
    |---------|-------|
    | The icons on the service cards had animations that did not match the site's design. | Animations removed were removed from services icons, these are not clickable or CTA elements, so I believe that coding animations for them compromises the user's attention. 
    | Stempedia logo was a fill colour background. | Stempedia logo updated: logo background was removed.
    | Contact info icons were a green fill colour, it's doesn't match with the new design | Continuing with the consistency and design of the site, the fill colour was changed for the icons in the footer "social links". The fill colour of the icons in "our section" would stand out against the dark background of the footer.
  [Go to Index](#developed-functionalities)

#### 6. Footer Redesign and Contact Section
[Commit 6367f9e](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/6367f9e9359b527de50bc30c6f510a5c3b49e7ab) + [Commit 5559039](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/55590398bdbc084f6fbecf930b1692f9fe59a7c7)
##### "Footer Redesign & Contact Section" + "Graces Corrections" 
  - Date: August 28-31
  - Files chaged: 8
  - Changes: +379 lines, -283 lines
  - Commits: 31
  - Pr #: 29 & 41
    ##### Footer:
    - A single section was created for contact details and social media icons. The colours of the were replaced with a single background colour matching the company's colours.
    - The footer has a wavy background, which gives it a modern look and a sense of movement. An eye-catching image has been added that floats above the wavy background, emulating the feeling of looking at the user with interest and waiting for action.
    - The social media icons lose their original gradient fill to harmonise with the new background colour of the section, instead taking on the same colour to add a neon glow effect. All are clickable and functional elements.
    - Contact details such as WhatsApp and email have been added, both of which are now clickable and functional elements.
        ***Responsive: Yes*** 🖥️​💻​📱​
    ##### Contact Form:
    - A contact form was created within the container. It has light backgrounds for its text fields and animation is added when the user clicks or types on the outline.
    - "Required" attributes are added to each field to facilitate validation and submission of accurate information.
    - User messages are sent through the EmailJS service, which has a free plan with 200 requests per month. Any upgrade to this service will be at the discretion of Udayam AI Labs.
    - The embedded Js code does not allow empty forms to be submitted, and when the form is completed, it displays a waiting animation before finally redirecting us to our home page
    - It is extremely important to clarify that the form is linked to one of this developer's personal accounts, which, once feedback is received from superiors, will be changed to the company's support emails.
        ***Responsive: Yes*** 🖥️​💻​📱​        
    [Go to Index](#developed-functionalities)

#### 7. ChatBot Redesign 
[Commit 9205b03](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/9205b03eb67e5dbc122f39f999e6607f97595a08)
##### "Grace's ChatBot Redesign"
  - Date: September 03
  - Files chaged: 5
  - Changes: +95 lines, -23 lines
  - Commits: 3
  - Pr #: 53
    ##### ChatBot (Prabha)
    - Changed the radius of the edges of the ‘chat-widget’ container to match the edges of the site's drop-down elements and cards.
    - A new gradient named ‘aurora’ was added, which is used in the ‘chat-header’, user message bubble, message send button, and ‘chat-toggle’.
    - A small robot image was added to highlight the chatbot's mechanics
    - A ::before element was created and animated for the ‘chat-toggle’, which emulates an incoming message notification
    - Some animations were removed and synchronised to give a sense of speed in the response time

    [Go to Index](#developed-functionalities)
 

#### 8. Contact Form Debugging 
[Commit 7199ff5](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/7199ff52110ac32e2e2096b4c17c9675c8f62283)
  - Files chaged: 1
  - Changes: +82 lines, -49 lines
  - Commits: 6
  - Pr #: 55
    ##### Contact Form: 
    - The contact form does not present any aesthetic alterations; however, a retry function is programmed in case of server failures, unstable internet connection, or website downtime.
    - If the resend function fails, messages corresponding to these errors are displayed and the user is asked to try again. In the most extreme case, the user is invited to contact the support team.
    - If errors occur when submitting the form, the user's data will not be deleted from the form; it will remain there until the user tries again and successfully sends the message.

    [Go to Index](#developed-functionalities)

#### 9. About Page
[Commit 18b3a00](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/18b3a0050e6b8804414052ba3a2f3b7eac1eda05) + [Commit 4ed981c](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/4ed981c58e310a129cec25d6fb15744c657c5608)
##### "Grace's About Section" + "About Section Corrections"
  - Date: September 06
  - Files chaged: 7
  - Changes: +951 lines, -305 lines
  - Commits: 9
  - Pr #: 56 + 58
    ##### About Page
    - An about.html file is created containing elements relating to corporate culture.
    - The sections "about", "team" and "partners" are moved to the new file about.html, and the remaining space in the file.html will be used for other elements.
    - A drop-down submenu is added for the 'About Us' link.
    - The content, styles, and functionalities of the request callback section were added to the page.
    - The native behaviour of the link to the about-us page was disabled, as it caused conflicts on mobile devices and prevented access to its integrated submenu.
    - Styles and conditions are added for accessing submenu items from mobile devices
    ***Responsive: Yes*** 🖥️💻 📱
    ##### script.js
    - 🔥 The script.js file contained duplicate code blocks that disrupted the functioning of the site on the new page (about.html). All the functions pointed to the same event and cancelled each other out or, in more drastic cases, were not executed.🔥
    🔧 To correct these issues, I ordered the functions according to their importance and frequency of use. All of them are executed when the document loads. 🔧
    - 🔥 The about-us page required the removal of some HTML elements, causing an error in the script.js file code.
    - The problem arose when attempting to access elements that no longer existed (such as training cards); the site entered a 400 status and did not allow the other statements to be executed. 🔥 🔧 To correct this behaviour on this and other pages that need to be added, I implemented individual validation for each of the elements that depend on js. If they are not embedded within that html file, the code will jump to a subsequent function that uses elements that are being used, for example chat-widget, navbar and goUp. 🔧
    ***Responsive: Yes*** 🖥 ️💻 📱

  [Go to Index](#developed-functionalities)  

#### 10. New Partners Section
[Commit 1c1d032](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/1c1d03269ae841eb4fbc0eeb9f5a377ff75cdd11)
  - Date: September 8
  - Files chaged: 20
  - Changes: +217 lines, -57 lines
  - Commits: 5
  - Pr #: 59
    ##### Partners Section
    - Seven new logos were added to represent partner companies. They were edited and resized using Photoshop software.
    Links to each company's website have been included, which open in separate browser tabs.
    - Each logo has a different colour palette that makes them eye-catching, but I applied an image filter to create consistency between the colours and the website design.
    - Scroll animation is added to the logo container.
    ***Responsive: Yes*** 🖥️💻 📱
    ##### JS File:
    - A function was created for the populate and positioning of each of the logos.
    - A function is created to stop the sliding animation of the elements.

  [Go to Index](#developed-functionalities)


#### 11. Download Brochure
[Commit 8fc1fad](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/8fc1fad91a928fe1c122cc8e58ca898db36a1c29)
##### "Download Brochure with email js"
  - Date: September 16
  - Files chaged: 15
  - Changes: +583 lines, -124 lines
  - Commits: 17
  - Pr #: 60
    ##### Services Section
    - A new action item is added for downloading files, which displays the contents of a pop-up window with the information required to download a document.
    - The layout of the "services" container was changed to optimally accommodate the new element.
    ***Responsive: Yes*** 🖥️💻 📱
    ##### index and about html
    - The new elements (button and modal window)were added to the corresponding documents.
    - The types of the input fields are changed to text, which allows them to support and obey the validateWithoutSpecialCharacters() function.️ ️ ️
    ***Responsive: Yes*** 🖥️💻 📱
    ##### script.js
    - A trigger event is added to display the contents of a pop-up window, which requires the user to enter personal details in order to obtain the PDF document (brochure).
    - Functions are added to prevent the entry of special characters, which can be used in any input fields deemed necessary. If the user is attempting to enter special characters maliciously, the contact and download forms will not work, generating alerts for the user to reverse this action.
    - 🔧 The multiple calls to emailjs generated conflicts between themselves, so this initialisation line was moved within the respective sending functions. 🔧
    ##### modal-window
    - The content of this section overlaps the other elements of the document, allowing the user to focus their attention and understand that their data is very important. The container also displays alert and success messages when their data has been sent correctly.
    ***Responsive: Yes*** 🖥 ️💻 📱
    ##### partners images
    - The images in the partners folder will be resized to achieve visual consistency and better display.
    ***Responsive: Yes*** 🖥 ️💻 📱

  [Go to Index](#developed-functionalities)


#### 12. Photo Gallery and Hero CTA Buttons
[Commit 523860e](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/523860e8644b5af2d184255462adce6fc1b3e49f) + [Commit e558835](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/e55883532c4ae20aeb6d117490f5c0f745bf2028)
##### "Gallery" + "Graces Adjustments"
  - Date: September 25 + October 2
  - Files chaged: 25
  - Changes: +1740, -446 lines
  - Commits: 26
  - Pr #: 62 + 68
    ##### about.html:
    - A new section and anchor was created to contain the gallery and sliding carousel.
    - The gallery section consists of three central elements: a filter system by category, a flex container for images, and a modal window for viewing images in large size.
    - The anchor for this section was included in the drop-down submenu "About Us".
    - The modal window opens only if the user clicks on one of the photos. They will immediately find a carousel of images with buttons for horizontal scrolling.
    - A button has been added under the training-highlights section to explore the event gallery.
    ##### script.js:
    - A constant is created to store the images and data for each participating institution.
    - Dynamic filtering system by institution added.
    - Full-screen images are triggered by the user's click. Once inside the container, the horizontal scrolling functions (prev-next) are activated, and support for mobile device users (swipe) has also been added.
    - While the modal container is open, other touch events are disabled, capturing the user's attention on viewing the photographs. When the user wishes to stop viewing them, they can press the close button or press the translucent area of the screen.
    - Keyboard navigation was added.
    - getCategoryName: The previous section has a row of buttons which, when pressed, sort the photographs according to the institution where the event took place.
    - The pop-up window can be closed in three different ways: by clicking on the close icon, by clicking outside the photos, or by pressing the Esc key.
    ##### styles.css:
    - Styles are added for the states of the filter buttons.
    - The small images have a jump effect when you hover over them with the mouse. 
    - The image carousel features smooth transitions between photographs.
    - Custom cursors are added according to the desired function (zoom in or out on images).
    - Photoshop: Images were scaled to the same dimensions, thus achieving visual consistency and reducing loading time.
    - The extra element in the Kolkata logo in the partners section has been removed, and the animation time and image size have been corrected.
        ***Responsive: Yes*** 🖥️💻 📱
    ##### Hero-Section and (index and about html):
    - New striking lements (cta buttons)were added to the hero section of each page.The spacing and distribution of elements is also corrected, taking advantage of the vertical space on small screens. 
    - The padding of some sections is corrected to improve visual consistency. ️ ️
        ***Responsive: Yes*** 🖥️💻 📱
    ##### partners images:
    - The images in the partners folder will be resized to achieve visual consistency and better display.
    ***Responsive: Yes*** 🖥 ️💻 📱

    [Go to Index](#developed-functionalities) 

#### 13. Services Cards
[Commit cac7628](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/cac7628b3a7926d33c25c685fc7786bddeccfc43)
##### "Grace's Adjustments"
  - Date: October 5
  - Files chaged: 3
  - Changes: +495, -658 lines
  - Commits: 7
  - Pr #: 73
    ##### Services Section (index.html):
    - New visual styles were added for our services cards.
    - The spacing and alignment of services-grid has been corrected. Likewise, some hover effects that were truncated with the new design have been removed.
    ***Responsive: Yes*** 🖥️💻 📱
    ##### script.js:
    - The content of each service card was considerable, so a function is implemented to contain and display them.
    ##### Results Section (index.html))
    - A new section has been added to showcase striking results, and users are invited to view our complete gallery. ️
        ***Responsive: Yes*** 🖥️💻 📱

    [Go to Index](#developed-functionalities)

#### 14. Book a Demo Form
[Commit 19c1d16](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/19c1d16b64fcec7c150d5b053edb9532588b6a68)
##### "Book a Demo Form and Images Optimization"
  - Date: October 9
  - Files chaged: 14
  - Changes: +755, -417 lines
  - Commits: 14
  - Pr #: 76
    ##### index.html:
    - A new button was included in the hero section, which, when is clicked, loads the styles of a new modal window containing a contact form. It's contains smooth animations in transitions and hovers, as well professional visual effects that reinforce the brand.
    - The new modal window contains a form to request a demo. However, this form is the same as the existing contact form in the footer, but with a different appearance.
    - ️Text fields with hidden visibility were added, which are necessary for the functioning of the js email template
    ***Responsive: Yes*** 🖥️💻 📱
    ##### script.js: 🛠️
    - Advanced Validation: Blocking of unauthorised special characters.
    - Specific validation by field type (telephone, email, text)
    - Immediate feedback to the user.
    - Status Animation: Loading states with custom CSS spinners.
    - Smooth transitions between button states.
    - Elegant error handling
    ##### Emailjs: 📧
    - Reception Template (Internal):
    - Corporate design with Udayam colours
    - Modular structure that adapts to both forms
    - Automatic contextual information
    - Responsive design for email clients
    ##### Auto-response template (users):
    - Built-in trust elements
    - Clear expectations for the user
    - Consistent branding Udayam
    ***Responsive: Yes*** 🖥️💻 📱
    ##### Corporate Image Optimization:
    - Some images with extreme oversaturation, I corrected this with professional colour balance while maintaining corporate identity. Technique: HSL curve adjustment + Brightness levels.
    - I identified some distrating backgrounds, i cleaned with cloning and patch tools (Photoshop)
    - New gallery ítems were added
    ***Responsive: Yes*** 🖥️💻 📱

    [Go to Index](#developed-functionalities)


#### 15. Forms Redesign
[Commit e24579d](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/e24579d005210a1d1a16e780089e30130b9b52a2) + [Commit ded3506](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/ded3506bfce6a82de572ed571aaf6b1cf6cfe49f) + [Commit 51b3a0f](https://github.com/Udayam-Bangalore/Udayam-AI-Labs.github.io/commit/51b3a0fd4acc6f9971a77bd83bf01d75c016e6c8)
##### "Download brochure form redesign" + "Book a demo and Download Brochure: Layout conflicts solved." + "Call request form redesign"
  - Date: October 14, 16
  - Files chaged: 7
  - Changes: +1331, -1068 lines
  - Commits: 18
  - Pr #: 81, 82, 84
    ##### index.html & about:
    - The modal window containing the download form has been relocated.
    - New styles are added for the modal window, and some classes are renamed to improve code readability.
    - New label styles addded for Book a demo Modal
    ***Responsive: Yes** 🖥️💻 📱
    ##### script.js: 🛠️:
    - The variables and functions for the operation of the download form are renamed.
    - Download Brochure Button: inner text fixed (before: enviar y descargar)
    - Elegant error handling
    ##### call-back-request-form:
    - Country selector with round flags
    - Functional validation and submission
    - Success toast notification
    - Modal with blocked scroll
    - The form's CSS styles are relocated within the main CSS file
    ***Responsive: Yes*** 🖥️💻

  [Go to Index](#developed-functionalities)


## Tools:
- Favicon generator: https://realfavicongenerator.net/
- Icons: https://fontawesome.com/ , https://iconos8.es/
- Google Fonts: https://fonts.google.com/specimen/Poppins
- Send Data Form: EmailJS 
- Photo Edition: Photoshop
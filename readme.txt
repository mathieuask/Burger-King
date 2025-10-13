================================================================================
BURGER KING FRANCE - BALANCED SCORECARD STRATEGY
Project Documentation & Usage Guide
================================================================================

PROJECT OVERVIEW
----------------
This project contains a complete business presentation about Burger King France's
strategic approach using the Balanced Scorecard framework. It includes:

1. Enhanced English presentation text (presentation_enhanced.txt)
2. Oral presentation notes/speaker script (oral_notes.txt)
3. Professional website (index.html, style.css, script.js)

All content has been professionally translated and improved from the original
French materials while maintaining the exact structure and key messages.


================================================================================
FILES INCLUDED
================================================================================

1. presentation_enhanced.txt
   - Complete presentation text in professional English
   - Covers all four BSC perspectives (Financial, Customer, Internal Processes,
     Learning & Growth)
   - Includes strategic relationships and conclusions

2. oral_notes.txt
   - Speaker notes organized by slide/section
   - 3-5 sentences per section for natural oral delivery
   - Includes Q&A talking points

3. index.html
   - Single-page website with all presentation content
   - Responsive design for desktop, tablet, and mobile
   - Accessible navigation with smooth scrolling

4. style.css
   - Burger King brand colors: Red (#e53935), Green (#27ae60),
     Dark Brown (#5D3311), Light Brown (#C9A66B)
   - Professional typography using Poppins font
   - Responsive breakpoints for all screen sizes

5. script.js
   - Mobile navigation toggle
   - Smooth scrolling functionality
   - Scroll animations and parallax effects
   - Interactive hover effects

6. readme.txt (this file)
   - Complete documentation and instructions


================================================================================
HOW TO VIEW THE WEBSITE LOCALLY
================================================================================

OPTION 1: Simple File Opening (Basic Viewing)
----------------------------------------------
1. Navigate to the "Burger King" folder on your Desktop
2. Double-click "index.html"
3. The website will open in your default web browser

Note: Some features like custom fonts may not load optimally with this method.


OPTION 2: Using a Local Server (Recommended)
---------------------------------------------
For the best viewing experience with all features working:

Using Python (if installed):
1. Open Terminal/Command Prompt
2. Navigate to the folder:
   cd "/Users/mathieuaskamp/Desktop/Burger King"
3. Start a simple server:
   - Python 3: python3 -m http.server 8000
   - Python 2: python -m SimpleHTTPServer 8000
4. Open your browser and go to: http://localhost:8000

Using VS Code Live Server:
1. Open the "Burger King" folder in Visual Studio Code
2. Right-click on "index.html"
3. Select "Open with Live Server"


================================================================================
HOW TO CUSTOMIZE TEXT CONTENT
================================================================================

Website Text (index.html):
--------------------------
1. Open "index.html" in any text editor (VS Code, Sublime Text, Notepad++, etc.)
2. Find the section you want to modify by searching for the heading text
3. Update the text between HTML tags:
   - <h1>, <h2>, <h3> tags contain headings
   - <p> tags contain paragraph text
   - Keep the HTML tags intact, only change the text inside
4. Save the file and refresh your browser to see changes

Example:
   FROM: <h3>Improve Customer Satisfaction</h3>
   TO:   <h3>Enhance Customer Experience</h3>


Presentation Text Files:
------------------------
1. Open "presentation_enhanced.txt" or "oral_notes.txt" in any text editor
2. Make your edits directly
3. Save the file


================================================================================
HOW TO REPLACE IMAGES
================================================================================

The website currently uses placeholder image references. To add real images:

1. Prepare your images:
   - Recommended format: JPG or PNG
   - Optimize file size for web (aim for under 500KB per image)
   - Suggested dimensions: 1920x1080px for hero, 800x600px for sections

2. Add images to the folder:
   - Place image files in the same "Burger King" folder as index.html
   - Or create a subfolder called "images"

3. Update image references in index.html:

   For the hero section background:
   Find: background: url('hero.jpg')
   Replace with: background: url('your-hero-image.jpg')

   For section images:
   Find: <img src="placeholder.jpg" alt="Description">
   Replace with: <img src="your-image.jpg" alt="Your Description">

4. Save and refresh your browser


================================================================================
COLOR CUSTOMIZATION
================================================================================

Burger King Brand Colors Used:
-------------------------------
- Primary Red:    #e53935  (Main brand color, buttons, accents)
- Success Green:  #27ae60  (Customer perspective, success indicators)
- Dark Brown:     #5D3311  (Text headings, footer)
- Light Brown:    #C9A66B  (Accents, icons)

To Change Colors:
-----------------
1. Open "style.css" in a text editor
2. Find the ":root" section at the top (lines 10-20)
3. Modify the color values:

   :root {
       --bk-red: #e53935;        /* Change this for primary red */
       --bk-green: #27ae60;      /* Change this for green */
       --bk-dark-brown: #5D3311; /* Change this for dark brown */
       --bk-light-brown: #C9A66B;/* Change this for light brown */
   }

4. Save and refresh your browser


================================================================================
FONT CUSTOMIZATION
================================================================================

Current Font: Poppins (loaded from Google Fonts)

To Change the Font:
-------------------
1. Choose a new font from Google Fonts (fonts.google.com)
2. In index.html, find the Google Fonts link (around line 8):
   <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&display=swap">
3. Replace with your chosen font's link
4. In style.css, find the body font-family (around line 30):
   font-family: 'Poppins', sans-serif;
5. Replace 'Poppins' with your new font name
6. Save both files and refresh


================================================================================
MOBILE RESPONSIVENESS
================================================================================

The website is fully responsive and works on:
- Desktop (1920px and above)
- Laptop (1024px - 1919px)
- Tablet (768px - 1023px)
- Mobile (320px - 767px)

Responsive features:
- Mobile hamburger navigation menu
- Stacked layouts for small screens
- Touch-friendly button sizes
- Optimized font sizes for readability


================================================================================
BROWSER COMPATIBILITY
================================================================================

Tested and working on:
- Google Chrome (recommended)
- Mozilla Firefox
- Safari
- Microsoft Edge
- Opera

Minimum versions:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+


================================================================================
OPTIONAL ENHANCEMENTS
================================================================================

Visual Polish Suggestions:
--------------------------

1. Add Real Photography:
   - Professional food photography of Burger King products
   - Restaurant interior/exterior shots
   - Employee team photos
   - Customer service moments

2. Add Data Visualizations:
   - Create charts showing the 10% revenue growth target
   - Pie charts for the four perspectives breakdown
   - Timeline infographic for 2025 goals

3. Add Icons:
   - Consider using Font Awesome or custom icon sets
   - Add icons to each objective for visual interest

4. Video Integration:
   - Embed a brand video in the hero section
   - Add video testimonials from customers or employees

5. Interactive Elements:
   - Add a calculator showing revenue growth
   - Create an interactive BSC diagram
   - Add tooltips with additional information

6. Animation Enhancements:
   - Add entrance animations using libraries like AOS (Animate On Scroll)
   - Create animated SVG illustrations
   - Add progress bars showing goal completion

7. Performance Optimization:
   - Compress images using TinyPNG or similar tools
   - Minify CSS and JavaScript for production
   - Add caching headers if deploying to a server


Technical Enhancements:
-----------------------

1. Form Integration:
   - Add a working contact form using Formspree or similar service
   - Integrate with email marketing (Mailchimp, etc.)

2. Analytics:
   - Add Google Analytics tracking code
   - Monitor user engagement and page views

3. SEO Optimization:
   - Add meta descriptions and Open Graph tags
   - Create a sitemap.xml file
   - Optimize page load speed

4. Accessibility:
   - Add ARIA labels for screen readers
   - Ensure all interactive elements are keyboard accessible
   - Test with accessibility tools (WAVE, axe)


================================================================================
DEPLOYMENT OPTIONS
================================================================================

To Publish Your Website Online:
--------------------------------

1. GitHub Pages (Free):
   - Create a GitHub account
   - Create a new repository
   - Upload all files
   - Enable GitHub Pages in repository settings

2. Netlify (Free):
   - Create a Netlify account
   - Drag and drop the "Burger King" folder
   - Get instant live URL

3. Vercel (Free):
   - Create a Vercel account
   - Import project from folder or GitHub
   - Automatic deployment

4. Traditional Web Hosting:
   - Use FTP to upload files to your hosting provider
   - Ensure all files maintain their relative paths


================================================================================
PRINTING & PDF EXPORT
================================================================================

To Create a PDF Version:
------------------------
1. Open index.html in your browser
2. Use Print function (Ctrl+P or Cmd+P)
3. Select "Save as PDF" as destination
4. Adjust settings:
   - Paper size: A4 or Letter
   - Margins: Default
   - Background graphics: Enabled (to keep colors)
5. Save PDF

Note: The website includes print-optimized styles for better PDF output.


================================================================================
TROUBLESHOOTING
================================================================================

Common Issues and Solutions:
----------------------------

Issue: Font not displaying correctly
Solution: Ensure you have internet connection (Google Fonts loads from web)
Alternative: Download Poppins font and install locally

Issue: Colors look different than expected
Solution: Check your monitor's color calibration and browser settings

Issue: Mobile menu not working
Solution: Ensure JavaScript is enabled in your browser

Issue: Smooth scrolling not working
Solution: Check browser compatibility; use Chrome for best results

Issue: Animations not playing
Solution: Refresh the page; check browser console for errors

Issue: Images not displaying
Solution: Verify image file names match exactly (case-sensitive)
         Ensure images are in the correct folder


================================================================================
SUPPORT & CREDITS
================================================================================

Project Created: October 2025
Purpose: Business School Presentation - Balanced Scorecard Strategy

Content Based On:
- Original French materials from "Burger King" folder
- Balanced Scorecard methodology by Kaplan & Norton
- Burger King France strategic framework

Technologies Used:
- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript (ES6+)
- Google Fonts (Poppins)

For Questions or Support:
This is a static demonstration project. For production use, consider:
- Hiring a web developer for advanced customizations
- Using a CMS (WordPress, Webflow) for easier content management
- Consulting with a digital marketing expert for SEO optimization


================================================================================
LICENSE & USAGE
================================================================================

This presentation is created for educational and business purposes.

Burger King brand, logo, and trademarks are property of Burger King Corporation.
This project is an academic presentation and not an official Burger King document.

You are free to:
- Modify the content for your presentation needs
- Use as a template for similar business presentations
- Share within your academic or business institution

Please ensure:
- Proper attribution when presenting
- Compliance with Burger King brand guidelines if using officially
- Respect for intellectual property rights


================================================================================
VERSION HISTORY
================================================================================

Version 1.0 (October 2025):
- Initial release
- Complete Balanced Scorecard presentation
- Four perspectives with detailed objectives
- Responsive website design
- Interactive features and animations


================================================================================
END OF DOCUMENTATION
================================================================================

For additional assistance or advanced customizations, consider:
1. Consulting the HTML/CSS/JavaScript documentation at MDN Web Docs
2. Using browser developer tools (F12) to inspect and debug
3. Searching for specific tutorials on web development platforms

Thank you for using this Burger King France Balanced Scorecard presentation!

Good luck with your presentation!

================================================================================


# Initiative 1.0.0
Develop a Hexo site to create a survival guide to help students learn about Windows Virtualization.
### Acceptance Criteria
* Website must load quickly
* Website must contain Introduction about the content
* Website must contain tutorials about set up
* Website must be clean and concise
* Website must have navigation bar 

# Epic 1.1.0: Website Access
* The Webpage should quickly load on a browser and display a homepage with navigation
### Acceptance Criteria for Epic 1
* Website should be accessible through standard browsers (Chrome, Safari, Opera, etc.)
* Users should be able to access website without a login

## User Story 1.1.1: Homepage Access
* As a student, I want to access the homepage of the website, so that I can navigate to sections easily

### Acceptance Criteria
* Homepage should be accessible at the root URL of the hexo site
* Homepage should display a navigation bar with links to sections (Background Info, How To Install, FAQ, etc.)
* Homepage should load with welcome message 
* Homepage must display properly on browser

## User Story 1.1.2: Rapid Deployment
* As a student, I want the website to load quickly, so I can view the content with little wait time.
### Acceptance Criteria
* Website should load all its contents per page within 5 seconds on standard connection (25 Mbps download)
* Images must be displayed when website is loaded
* The webpage must be fast and have quick response time (under 200ms)

***

# Epic 1.2.0: Content Development
* The webpage must provide an introduction on the material as well as tutorials on set up and an FAQ. 
### Acceptance Criteria
* Content must be displayed in its own separate sections
* All content must load upon page deployment without issues
* Content should be written in clear and concise language
* Content must be organized in logical flow, starting with basic and advancing further
* No grammatical or spelling errors must be made

## User Story 1.2.1: Introduction to Virtualization
* As a student, I want an introduction to windows virtualization, so I can understand the basics and why it would be needed.
### Acceptance Criteria
* Intro must be beginner friendly and explain virtualization in simple terms
* Include examples of how virtualization is applied
* Introduce WSL2 and Ubuntu and add information as to why it's used
* Add reference links to pages of official resources (WSL2/Ubuntu)
* Content should be structured with headings

## User Story 1.2.2: Set-Up Tutorial: WSL2/Ubuntu
* As a student, I want the site to have a tutorial of a step-by-step guide on WSL2, so I can understand how to set up Linux on my Windows Computer
### Acceptance Criteria
* Guide must include instructions on how to set up WSL2 and Ubuntu
* Add images or snapshots for visual assistance for each step
* Include any prerequisites, if any
* Conclude set up guide with an example of a successfully running virtual machine

## User Story 1.2.3: Frequently Asked Questions
* As a student, I want an FAQ section where I can find common questions or issues other students may have, so that I can resolve problems without having to search elsewhere
### Acceptance Criteria
* The section must address common issues
* The section must include common questions people may have
* Each issue must have a step-by-step troubleshooting guide
* Visual aids must be included to identify problems

***

# Epic 1.3.0: User Interface/Experience
The webpage must be visually appealing to the user, as well as having common site navigation with a search bar
### Acceptance Criteria
* Webpage must be fully responsive in three major browsers: Chrome, Safari, Edge
* Navigation must remain accessible wherever the user scrolls to
* Color scheme and font must remain consistent throughout
* Webpage must be visually and aesthetically appealing
## User Story 1.3.1: Clean Homepage
* As a student, I want the website to be clean and organized, so I can find what I need with ease.
### Acceptance Criteria
* Homepage should feature a simple layout
* Section titles should be clear 
* Navigation must be accessible from the header and include all major sections
* Search bar should be displayed on homepage to allow quick access

## User Story 1.3.2: Webpage Design
* As a student, I want the webpage to be visually appealing with consistent color and font, so that I can view content in an aesthetically pleasing way
### Acceptance Criteria
* Website should use a color palette that is easy on the eyes, but accessible to the colorblind
* Fonts should stay consistent throughout the site and be easily readable
* Images should be relevant and enhance understanding
* Headings should be distinguishable through font size, weight, or even font

## User Story 1.3.3: Navigation Menu
*  As a student, I want the navigation menu to be easy to access, so that I can quickly navigate to what information I need
### Acceptance Criteria
* Navigation bar should be displayed in main header the top of the page (try to make a sticky navbar that stays on top)
* Navigation menu items must link to key sections for quick access

## User Story 1.3.4: Browser Usage
* As a student, I want consistent experience across all browsers, so that I can access the webpage with any browser
### Acceptance Criteria
* Website should be fully functional on major browsers: Chrome, Safari, Edge
* All UI components should display and function across all browsers
* Site should remain the same across all 3 browsers
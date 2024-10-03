#  Introduction to Hexo
## Some Important Commands
* [`hexo clean`](https://commandmasters.com/commands/hexo-common/) - deletes the cache file (`db.json`) and the generated static files in the `public/` directory. This is useful when you want to ensure that all generated files are fresh and there are no remnants from previous builds that might cause issues
* [`hexo generate`](https://hexo.io/docs/commands) - The `hexo generate` command compiles your site’s content, layouts, and other assets to create static files. These files are then placed in the `public/` directory, ready to be served by a web server. Essentially, it transforms your dynamic content into a static website.
* [`hexo depoy`](https://hexo.io/docs/one-command-deployment) - `The hexo deploy` command is used to deploy your Hexo site to a specified server or hosting service, such as GitHub Pages, GitLab Pages, or other platforms]. This command pushes the generated static files from the `public/` directory to the configured deployment destination.
* `hexo server` - starts a local server
### Overview:
* Hexo is a fast, simple, and powerful blog framework.
* It uses Markdown for writing posts and has a rich plugin ecosystem.
#  Installation
### Prerequisites:
* Ensure Node.js and Git are installed.
* Verify installations with `node -v` and `git --version`.
### Hexo Installation:
* Install Hexo CLI globally: `npm install -g hexo-cli`.
* Create workplace folder `mkdir <folder>`
* Move to folder `cd <folder>`
* Create a new Hexo project: `hexo init`.
* Navigate to the project folder and install dependencies: `npm install`.
### Create Content
* Use command `hexo new post "<post name>"` ex: `hexo new post "My First Page"`
* Generate static files using `hexo generate`
* Preview site using `hexo server`
* This will create a site in your local host
## GitHub Deployment
* Create repository on github
* Install deployment plugin in the terminal with `npm install hexo-deployer-git --save`
* Edit the `_config.yml` file in the hexo project directory to include repo details
* [I used vscode by using command `code .` and opening the files in vcsode
* Go to `_config.yml` file, go to `#Deployment` and input the following code:

> deploy:
  
  > type: git
  
 >  repo: https://github.com/yourusername/yourrepo.git
  
 >  branch: main


***

# Project Structure
### Directory Overview:
- `source`: Contains your content (posts, pages).
- `themes`: Contains themes for your site.
- `scaffolds`: Templates for new posts and pages.
- `public`: Generated static files.
- `_config.yml`: Main configuration file.
# Creating Posts and Pages
### Creating a Post:
* Command: `hexo new post "My First Post"`.
* Edit the Markdown file in `source/_posts`.
### Creating a Page:
* Command: `hexo new page "About"`.
* Edit the Markdown file in `source/about/index.md`.
# Writing Content
### Markdown Basics:
* Use Markdown syntax for formatting.
* Include front-matter (YAML) at the top of files for metadata.
### Embedding Media:
* Embed images, videos, and other media using Markdown.
# Themes
### Installing Themes:
* Download a theme and extract it to the `themes` directory.
* Update `_config.yml` to use the new theme.
### Customizing Themes:
Modify theme files in `themes/<theme-name>`.
Customize CSS, layouts, and partials.
# Plugins
### Installing Plugins:
* Find plugins on the Hexo website or npm.
* Install via npm: `npm install <plugin-name> --save`.
* Configure plugins in `_config.yml`.
### Popular Plugins:
* SEO, sitemap, RSS feed, and more.
# Deployment
### Deploying to GitHub Pages:
* Install the deployer: `npm install hexo-deployer-git --save`.
* Configure deployment settings in `_config.yml`.
* Deploy with: `hexo deploy`.
### Other Deployment Options:
* Deploy to other platforms like Netlify, Vercel, etc.
# Advanced Configuration
### Custom Configurations:
* Modify `_config.yml` for advanced settings.
* Configure URL structure, pagination, and more.
### Environment Variables:
* Use environment variables for sensitive data.
# Troubleshooting and Tips
### Common Issues:
* Fix common errors like missing dependencies or incorrect paths.
### Performance Tips:
* Optimize images, use caching, and minimize CSS/JS.
# Customizing the Hexo Configuration
### Global Configuration:
* `_config.yml` is the main configuration file where you can set global settings like site title, URL, author, language, and more.
* Example settings: 
> title: My Blog

> subtitle: A blog about tech

> description: This is my personal blog.

> author: Your Name

> language: en

> timezone: America/New_York
# Advanced Theme Customization
### Custom Layouts:
* Create custom layouts by editing or adding files in the `themes/<theme>/layout` directory.
* Use EJS, Pug, or Swig templating engines to define layouts.
### Custom CSS and JavaScript:
* Add custom styles in `themes/<theme>/source/css`.
* Add custom scripts in `themes/<theme>/source/js`.
# Using Hexo Plugins
### SEO Optimization:
* Install SEO plugins to improve search engine visibility.
* Example: `hexo-generator-seo-friendly-sitemap` for generating sitemaps.
### Analytics:
* Integrate Google Analytics or other analytics tools using plugins.
* Example: `hexo-analytics` for Google Analytics integration.
# Managing Content
### Drafts:
* Create drafts using `hexo new draft "Draft Title"`.
* Drafts are stored in the `source/_drafts` directory and can be published later.
### Categories and Tags:
* Organize posts using categories and tags.
* Define categories and tags in the front-matter of posts:
> title: My Post

> date: 2024-10-01

> categories: [Tech, Programming]

> tags: [Hexo, JavaScript]
# Deployment Strategies
### Continuous Deployment:
* Set up continuous deployment with services like GitHub Actions, Travis CI, or CircleCI.
* Automate the deployment process to deploy changes automatically when you push to your repository.
### Custom Domains:
* Use a custom domain for your Hexo site by configuring DNS settings and updating `_config.yml`.
# Performance Optimization
### Image Optimization:
* Use plugins to optimize images for faster loading times.
* Example: `hexo-asset-image` for managing images.
### Minification:
* Minify CSS, JavaScript, and HTML files to reduce file sizes.
* Example: `hexo-html-minifier` for HTML minification.
# Backup and Version Control
### Git Integration:
* Use Git for version control to track changes and collaborate with others.
* Regularly push your Hexo project to a remote repository like GitHub or GitLab.
### Backup Strategies:
* Regularly back up your Hexo project files and content.
* Consider using cloud storage services for additional redundancy.


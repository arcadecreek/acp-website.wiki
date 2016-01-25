##File Structure
If you take a look at the master branch, you'll see that the file structure is a bit of a mess. This makes keeping code up-to-date much harder than it should be, and poor file structure tends to compound itself as you add new code. To remedy this, the redesign has a specific set of structures and best practices that I'll layout to hopefully make things clear moving forward. 

When you first enter the repo, you'll see several folders (`app` and `docs`) and several files (`gulpfile.babel.js`, `package.json`, and `README.md`). 

###`app`
The `app` folder is the root folder for our website. This is where all the files (html, css, js, images, icons, etc) that show up on our website will live. This page will mostly focus on the guts of `app` because this is where the problems started with the old site. 

###`docs` & files
This folder contains documentation regarding the Google Web Starter Kit build process we're using. I cover this in more detail in the Redesign Build Tooling page. The other files (`gulpfile.babel.js`, `package.json`, and `README.md`) also work with the build tooling (except for Readme, which is a file so Github has something nice to display on the repo's home page).

###Inside `app`
* `index.html`: The home page; what you see when you visit www.arcadecreekproject.org
* `assets`: folder containing subfolders that will house most website assets (images, videos, icons, etc)
     - `images`: stores all images on the site. Each page will have it's own subfolder (i.e. studies page has a studies folder that contains all images used on that page)
     - `plugins`: contains js plugins from the template. Shouldn't need to touch.
     - `pages`: contains template specific assets. Shouldn't need to touch (although you will likely need to reference files stored here)
* `about`: files regarding the about page (pretty much just index.html)
* `contact`: files regarding the contact page (pretty much just index.html, perhaps a php mailing script)
* `recognition`: files regarding the recognition page (pretty much just index.html)
* `studies`: files regarding the studies page (pretty much just index.html)

* `styles`: CSS files are stored here (excepting template specific CSS). I'd like to use Sass, but I'm still deciding if that's a necessary addition to our process.
* `scripts`: js files are stored here (excepting template specific js files and plugins).
## Release Notes

The current version of the website is in development stage 2.0 and fully fledged to carry out online transactions.

Features made so far up to this release include:
* The ability to purchase, filter and compare both shoe and non-shoe product items.
* The ability to create new blogs and pages.
* The ability to add additional custom CSS, either in-line using the Shopify admin's code editor, or by creating additional CSS classes within the CSS folder named contained in the folder called static (in brief: static/css/style.css).
* A user-friendly UI.
* Sustainability scores with descriptions for different product items.
* A greyed out option for shoes which are yet to be given a sustainability score.
* A contact page.
* Optionality to add excerpts to blog or images.
* A newsletter subscription.
* Links to donate to Repairel as well as media links to follow the platform.
* A responsive mobile design.


## Known Issues & Considerations
* The checkout entails having to use a pop-up window. While it is an option to use Shopify's shopping cart, it should nevertheless be possible to add additional backend Javascript in order to make the checkout occur within the same page, without the need to redirect in a new window. However, this requires a developer who is familiar with integrating Shopify's checkout this way. While the student team originally intended for this to be achieved, the time requirement was more than what was available. With a proficient developer who has experience with Shopify's checkout system, it should be simple to achieve a nice and unique checkout design that matches REPAIREL's vision of it.
* Adding additional filters would entail making any necessary additions within the script.js found within static/js/script.js. The original specification showed a finite number of filters being required; however, in case of needing further futureproofing, a developer should be able to make certain slight tweaks to the code in order for the filter to display options dynamically (in simple, to remove the need to have to update the scrit.js file whenever a new filter option might want to be added).
* There is a Figma design for the filter which the team did not manage to implement due to time restrictions as it would demand refactoring to be done to original design. This task is feasible and any good frontend developer should be able momdify the script.js and style.css files accordingly to match the desired Figma design (that had checkboxes instead).
* At some point, the site might want to add cookies. A Javascript developer can assist with this in a short amount of time.
* Removing margins on the landing page and having full cover-images that expand the entire screen width are optimal so a CSS developer should be able to manage tweaking the CSS to accomodate this change.
* A domain name to replace the currently verbose one.
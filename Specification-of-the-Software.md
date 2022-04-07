# Table of Contents

* [Project Statement](#Statement)
* [MoSCoW](#MoSCoW)
* [User Personas](#User-Personas)
* [User Stories](#User-Stories)
* [Figma Mockups](#Figma-Mockups)
* [Software Architecture](#Software-Architecture)
* [New Developer's Bootstrap](#New-Developer's-Bootstrap)
* [Additional Sections](#Additional-Sections)

# Project Statement

## Product Description
Repairel Sustainable Footwear Retail & Activism platform is the one-stop shop for buying shoes online and learning how to effect change, not just as consumers but as citizens, thus enabling customers to take empowered action. The project champions transparency, with profits being reinvested in system change.

## Project Vision

The platform will have a selection of ethical footwear at differing price points from refurbished second-hand shoes to new ethical and sustainable shoes crafted by other UK-based brands pre-vetted by REPAIREL. The sustainability comparison feature will present impact information about the brand to help customers make informed decisions about what they are buying, with scored ratings being based off of REPAIREL's ethics & sustainability framework.  

Stage 1 of REPAIREL (Sustainable Footwear Retail & Activism platform) will focus on making it easier and more viable for individuals to shop sustainably for footwear. It will no longer be the extremely difficult and confusing thing, which market and user research has shown to be the case with currently available solutions). 

Products and services under  theSFR&A platform are focused on individual consumers, because we believe that individuals also have a vital role in the economic recovery from Covid-19 and for achieving UK's carbon targets. With our products and brand story-telling we want to educate the consumers and influence them to change their purchasing behaviour in order to increase the demand for sustainable footwear products and ultimately for more companies to change their offering to meet that demand. This consequently would reduce material use and as you scale down material use, you scale down energy demand and therefore you make it much easier to transition to renewables fast enough to avert climate breakdown.    Our products and services under Stage 1 (SFR&A platform):

## Overall Goals

* Developing an accessible, scalable and informational website.
* Allowing consumers to buy ethical and environmentally friendly shoes.
* Building awareness of the environmental crisis which the fashion industry faces.
* Addressing the climate change emergency.


## What the Main Site Functionalities Include:

* Carrying out purchases of shoe items.
* Comparing sustainability ratings of products.
* Allowing users to request for products which are temporarily out of stock.
* Enabling users to learn and read more about the ethics and sustainability of shoe products, as well as GDRP regulations and compliance.

# MoSCoW

## Must have (MVP):
* Functionality to purchase products and add items to a cart (checkout integration).
* Product filtering and comparisons.
* Wishlist.    (Deprecated as per client request.)
* Ethics and Sustainability scores of products.
* Shopify API integrated to facilitate product monitoring and purchasing.
* Registration and request forms.    (Deprecated as per client request.)
* Option for users to donate.
* Suitable means of deployment.
* Appropriate pages typical of a retail store (e.g., GDPR, Terms & Conditions).

## Should have:
* Consistent UI/UX and helpful navigation menu on both desktop and mobile devices.
* Contact information and media links.
* Discounts.
* Relevant information about the organisation (About and FAQ).
* Company name in the domain.
* Company logo.
* Company location information and business hours.
* Site analytics.
* Helpful and easy to understand documentation.
* Grey filtering for products without a sustainability rating

## Would be nice to have:
* Infinite Blog posts to be able to be created.
* Infinite Page sections to be able to be created.
* Video walkthrough, Wiki or gif references to help, especially after product hand over to the client once done.

# User Personas

## Types of users

* Children
* Adults
* Nature Lovers
* Brand Loyalists 
* Individuals on a Budget

## Personas
### Alex
Alex's son, Jack, will be having his tenth birthday in a week. Currently, Alex is looking to buy James his dream shoes: a pair of Nike trainers. However hearing about the bad ethics and sustainability strategies of some shoe brands, Alex feels slightly frustrated to buy his son a shoe product due to the lack of transparency he finds when shopping online at some retail sites.

### Carlos and Maria
Carlos is a university student who loves to buy refurbished shoes since they tend to be cheap and this helps him to live within his means. On the other hand, Maria, Carlos's best friend from middle school, is an enthusiast when it comes to sustaining the planet through whatever means. One of Maria's wishes is to discover a shoe retail store that will help her buy only shoes which are sustainable and healthy to the environment; similarly, Carlos wants a store that can save him some extra pounds and pennies, and the planet alongside with it.


### Michael
Michael has an issue: he is a shoe shopping addict and he has been this way for the past two decades. He is worried that he has more shoes than he needs, and so his desire is to donate the shoes which he longer has need of keeping due to no longer using them, the which would benefit others more than himself. Yet, he is having trouble deciding which organisation to donate to because he wants his donation to make a difference and help others, but not all online shoe stores are open about their shoe selling practices.


### Abigail
Abigail is a grandmother. She has simple needs when she shops for her shoes: first, she prefers to shop from a store which is ethical in its dealings; second, and more importantly, she likes a site which isn't too hard for her to navigate. So, if she wants to quickly buy a fresh pair of Adidas shoes (her top brand), then she shouldn't have to run through the dilemma of having to spend a lifetime trying to figure out how to make a purchase or read about things. If she wants to buy something, it should be a simple and quick clickety-click.

# User Stories
As a customer, I want to be able to:

* Make informed decisions about my purchases and align them with my values.
* See fully transparent sustainability scores of different shoe brands.
* Search for products which cater to my fashion sense.
* Read relevant information about products, including shoe size and amount in stock.
* Request shoe items that are currently unavailable.
* Compare shoe products according to their ethics and sustainability ratings.
* Donate footwear which I no longer have need of.
* Select refurbished shoe products which fit within my budget range.
* Have a wishlist of products that I would like to buy.
* Add items to my shopping cart.
* Follow media links to help keep me up to date with latest news about Repairel.
* Enjoy a convenient user interface which makes it simple for me to shop with no fuss.

# Figma Mockups
[Desktop](https://www.figma.com/file/I9UyDTpW0DMoy2qFutk610/Desktop-Website-v2?node-id=965%3A549)

[Mobile](https://www.figma.com/proto/I9UyDTpW0DMoy2qFutk610/REPAIREL-Mobile-Website?node-id=1%3A2&scaling=scale-down&page-id=0%3A1&starting-point-node-id=1%3A2)

# Software Architecture

![image](https://user-images.githubusercontent.com/77248542/162233234-fea71d56-41d9-4aa5-b659-dd80fce8148f.png)

## The Architecture and How It Works

Shopify provides a rich environment which many retail stores are able to capitalise on in order to save lots of effort that would otherwise go into crafting a full-stack retail store. For instance, updating of stock order items, the customer base, email listings, affiliate prmotional links, and much more.

Django is a high-level Python web framework that focuses on designing web applications in a manner which is quick, clean, and pragmatic. It offers a convenient template rendering system and follows the model-view-controller design pattern. As such, Django is a very popular framework to work with, either for the frontend or backend, and even both.

For this software project, the design of the architecture works as follows:

Within the project directory, _repairelapp_, the API endpoint stored inside of the shopify file establishes a connection between the frontend of the website (Django) and the backend (the Shopify store). Before the connection can be made with the Shopify store, an access key and password is required, which is stored inside of a secret keys file on a local system or within an environmental variabe when deploying the website remotely.

After a connection is established between the Django middleware and Shopify backend API, data is retrieved from the store, contexualised within Django's view system and then rendered as a final html containing the corresponding page items.

![image](https://user-images.githubusercontent.com/77248542/162233357-7d6c609a-db6d-48fd-b7af-db6a1e4766ba.png)
![image](https://user-images.githubusercontent.com/77248542/162233387-a59bf1d9-0fc5-4685-a789-b6605e808c8c.png)

The main advantage to having access to the API is that it provides numerous access points to collect data about different aspects of the store and to update them correspondingly. Data such as those existing for products, pages and blogs are found within separate sections of the json files located within the API, alongside the cart and checkout flow. 

![image](https://user-images.githubusercontent.com/77248542/162233453-bed0eaf5-e73f-4d72-a5a1-d85c49e41c5a.png)

The Django code repository is tested through Gitlab's CI pipeline and linked to AWS Elastic Beanstalk where the remote server is hosted and the website deployed. 

![image](https://user-images.githubusercontent.com/77248542/162233503-b9665aac-425c-43eb-be0d-b65e47af0ee7.png)

# New Developer's Bootstrap

## Where can I go to add new views and URLs?
    ├── repairelapp/urls.py      # Add new URLs here
    ├── repairelapp/views.py     # Add new views here

## Where can I extend the Shopify endpoint logic further?
    ├── repairelapp/shopify.py   # Update existing logic or add new ones here

## Where can I create new templates?
    ├── templates                # Add new HTML templates here

(Note: The base.html template is what all other templates are currently extending from.)

## Where can I modify the CSS, Javascript and local images?
    ├── static/assets/           # Add images or icons here
    ├── static/css/style.css     # Add or update any css here
    ├── static/js/script.js      # Add or update any javascript here

(Note: you can also create a media folder if you like as usual. The team has not created one as there was no need to; however, future developers might like to do so when a potential time comes for when it might be needed.)

## Where can I change the projects main configuration settings?
    ├── repairel/

## Why is there no keys.py?
Due to security reasons, this file is not posted in the repository. It's necessary to request the file from an owner of the software.

## Do I need to configure the forms, admin or models files?
No, it's not necessary. The Shopify admin is more appropriate to use as it is more user-friendly (has its own custom template provided by default from Shopify), and it's easy to update or manage the models via the storefront itself, as well as any required form logic.

## What do template tags do?
They more or less act as convenience functions when dealing with template logic and similar.

## The context processor includes a single function for the cart?
Yes, the function is relevant as it is part of what makes the cart operate as it does.


## How to go about updating the views?
It's simple. Each class view has been named appropriate to indicate what logic it handles.

So:

IndexView | The view that handles the index page.

ShoeView | The view that handles the logic to show information for a specific shoe being viewed, and also allowing the shoe to be added to the cart.

ShoesView | The view that handles the logic to display all shoes. It can also filter based on a given tag from the Shopify admin (how the page filters work in other words).

ShoppingCartView | The view that handles the logic for the products stored in the shopping cart.

NewsletterView | The view that handles the logic for the newsletter. It makes use a helper connect() method to gain write privilege to be able to allow users to subscribe their emails to the newsletter.

AllBlogsView | The view that handles the blogs page.

BlogView | The view that handles the logic for a specific blog article.

AllPagesView | The view that handles the pages page (as odd as it sounds).

PageView | The view that handles the logic for a specific page.

404View | This view was originally added, not as a requirement, but because it might have been nice to have a custom 404 page in case a non-existing URL tried to be accessed. It was left as a starting point in case for any future developer to work off of.

## How to go about updating the shopify API logic?
Different classes exist corresponding to different elements of the store that you can change. The data stored within shopify.py as class attributes reflects similar data that can be found within the JSON files of the Shopify store itself.

For instance, here's a snippet of the products.json:

![image](https://user-images.githubusercontent.com/77248542/162231738-4bc4b12b-8e15-424c-86c9-381ad7f1bb38.png)


Shopify provides documentation of how to fetch this data from the API, for [example](https://shopify.dev/api/admin-rest/2022-01/resources/product#top):

![image](https://user-images.githubusercontent.com/77248542/162231779-a2eefb80-67e3-4ed3-9150-f2e1a748cec8.png)


Notice that this shows the endpoints on the right hand-side for the products.json components. If you look at the left menu, you can explore other areas and modify them as well as the logic behind it is similar. This is essentially what is going on in the file:

* Relevant data is being brought from the API endpoint,
* Classes exist to store certain things: e.g., class BlogPost and ShopifyProduct,
* Fields are consequently made to reflect data in the JSON dictionary,
* A constructor method exists to create an object model of a data block,
* Get methods are used to retrieve certain elements (e.g., a particular blog) from the API endroint, whereas methods named similar to all_something retrieve all the data from the JSON dictionary.

This is the fundamental flow of the code. The code itself is self-descriptive and additional helper comments exist as well. From this information, it should be possible to extend further and accomodate any additional features as time progrsses with the website.

Here's an example of the BlogPost class and how it works:

class BlogPost:   <-- A class to represent a BlogPost object

    def __init__(self, title, date, body, excerpt, image): <-- An initialiser for the attributes correlating to the blog

        self.title = title   
        self.date = date
        self.body = body
        self.excerpt = excerpt
        self.image = image      <-- Simple fields being initialised

    def all_articles():    <-- Accesses blogs.json based on ID for getting articles which will be added to a list
        r = requests.get(shopify_api + "blogs.json")
        blog = r.json()["blogs"][0]["id"]
        articles = requests.get(shopify_api + f"blogs/{blog}/articles.json")
        article_list = articles.json()["articles"]

        articles = []
        for article in article_list:
            articles.append(_shopify_construct_article(article))  <-- An article is constructed and added to the list of articles

    def _shopify_construct_article(article): <-- The constructor for an article with the logic included to do so. (The code should be self-explanatory if you read it.)

## How do I add to the test suite?
    ├── repairelapp/tests.py      # Simply add further tests here

(Note: You can also add a folder with additional mini.json files to carry out some extra deserialisation tests.)

## Main Content + Elastic BeanStalk

![image](https://user-images.githubusercontent.com/77248542/162230694-c51986fd-5b8b-4f2e-bb45-3ca8abb99301.png)

## Static Directory

![image](https://user-images.githubusercontent.com/77248542/162230734-ef09610c-db68-4e82-9e41-18eff2565f0a.png)

## Templates Directory

![image](https://user-images.githubusercontent.com/77248542/162230772-c676fea0-aa33-414a-a962-b69ae77015cd.png)

## Repairelapp Directory

![image](https://user-images.githubusercontent.com/77248542/162230805-a6ed8a51-d84c-4b0f-999c-58607d8a5221.png)

## Repairel Directory

![image](https://user-images.githubusercontent.com/77248542/162230834-8c723d9b-f169-4248-96cd-5a25cbc247d8.png)

# Additional Sections
* [User Guide](https://github.com/Repairel/repairel-shopify/wiki/User-Guide)
* [Accessing the Shopify Admin](https://github.com/Repairel/repairel-shopify/wiki/Accessing-the-Shopify-Admin)
* [Release Notes, Known Issues & Considerations](https://github.com/Repairel/repairel-shopify/wiki/Release-Notes,-Known-Issues-&-Considerations)
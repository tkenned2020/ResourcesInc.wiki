# Users

## Sign Up

As an unregistered/unauthorized user, I want sign-in capabilities via a sign-in form to ResourcesInc, so I can gain access to all site features.
* enter my email, full-name, username, and password on sign up form.
* upon successful submission: login and redirect to home
* upon unsuccessful submission: see errors and valid entries on a repopulated form.  


## Log in
As a registered/unauthorized user, I want log-in capabilities via a log in form to ResourcesInc, so I can access my profile.
* enter my email, username, and password on log in form
* upon successful submission: login and redirect to home      
* upon successful submission: see error(s) and reset the log in form


## Demo User
As an unregistered/unauthorized user, I want to click the demo button so I can access all of the site's features without making an account.
* click a defined demo login button that'll redirect to home


## Log Out
As a logged in user, I want to log out via a log out button on the navigation bar so I can end my session.
* upon logout: end session, secure user data, and redirect to the home page

---

# Material/Documentation

## Create Material/Documentation
As a logged in user, I want to post a new material/documentation on a specific subject/topic so others can view my material and use it to their benefit.
* enter material/documentation details: 
  * title
  * subject
  * synopsis
  * detailed content
  * links to other resources
  * citation
* upon successful submission: publish material/documentation and redirect material/:id page
* upon unsuccessful submission: see errors and valid entries on a repopulated form.  


## Viewing Material/Documentation
### Subject:
As any user, I want to view a collection of material/documentation that is grouped by specific subjects so I can learn about my area of interest.
* view a group of material/documentation sectioned by subject on the homepage
* click on the material/documentation that'll take me to the material/documentation's page


### Individual Material/Documentation:
As any user, I want to view a selected material/documentation's details so I can gain a overview of what this material is covering.
* Details include:
  * title
  * subject
  * synopsis
  * detailed content
  * links to other resources
  * citation

### My Material/Documentation:
As a logged-in user I want to view material/documentation I have created as well as how many views I "visitors" it has so I can know how useful it was to others.
* view a selection of my material/documentation on my profile page
* click an individual material/documentation taking me to its page 


## Update material/documentation 
As a logged in user and owner of the material/documentation, I want to update the material/documentation's details so I change the content to correct any errors and update the contents accuracy.
* view an edit button on the material/documentation's page, if it belongs to me
* click for material/documentation edit form 
* click the delete button on material/documentation's page to erase the material/documentation


# Comments: 
As any user, I want to view the comments that are linked to an individual material/documentation's page

As a logged in user, I want to create comments on other's material/documentation as well as my own.
When on the `material/:id` page:
* I can click on a comment button to create and place a comment under the material/documentation.

* As the creator of a comment, I want to have the ability to:
 * edit my existing comment
 * delete my existing comment 

# Search

As a user, I want to search for specific material/documentation so I can find material/documentation that fit my search criteria.
* view a search bar at the top of the page that allows me to enter my search criteria
* submit my search to view a page that displays material/documentation that fit my search criteria
* click an individual search result to view the material/documentation's page 

---

# Explore 
As a user, I want to be able to click on an Explore link/button so I can browse through different material/documentation that comes from different subjects 
* click the "Explore" link in the navigation header so that I can have exposure to a list of material/documentation that's on varies topics/subjects.
* click on the material/documentation that'll take me to the material/documentation's page 
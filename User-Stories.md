## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login. Please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login. Please try again.```
- Should logging in use session-based or use token-based authentication?
  - We will use token-based authentication

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login. Please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login. Please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route



## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access EasySheets**.

### Questions

- Will the user enter a username and an email address to signup?
    - Yes, both will be required.
- Will we confirm their password during signup?
    - Yes, this will be confirmed.
- Where should the user be redirected after signup?
    - The splash page, but authenticated this time.
- What happens if the user with the username or email already exists?
    - The user will have an error displayed.
- What happens if the user enters the wrong password confirmation?
    - The user will have an error displayed.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
    - **When** I'm on the `/` route
    - **Then** there will be a signup form with an email, username, and password
   field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in.

## Demo User

As a **first-time user who just wants to demo EasySheets**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access EasySheets without having to go through
the trouble of creating a new account**.

### Questions
- What routes are used?
    - The login route will be utilized with demo/test user information
- Will the demo user have all functionality of a normal user?
    - Yes, the demo user can create, edit, or delete characters.

### Acceptance Criteria

1. **Given** that I am a logged out user
   - **When** I click the demo user button
   - **Then** I will be logged into a demo account.

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- What routes will be utlizied?
    - The user logout route will be used to delete the user token
Where will the user be redirected to when logged out?
    - The user will be redirected to the logged out, home page

### Acceptance Criteria

1. **Given** that I am a logged in user
    - **When** I click the logout button
    - **Then** I will be logged out of the website, with my user token being removed from state.
2. **When** I log out
    - **Then** I will be redirected to the home page as a logged out user.

## Logged Out Splash Page

As a **logged-out user**, I want to **see the content on the splash page**, so that I can **view the examples or sign up/login**.

### Questions
- What will logged out users see when viewing the splash page?
  - Logged out users wil see an 'about the site' description along with an example character card and example character sheet. They will also see login and sign up forms.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
    - **When** I navigate to `EasySheets.com/`
    - **Then** I will see a login in form.
2. **When** I click on the sign up button (while displaying the login form)
    - **Then** I the login form will switch to the sign up form.
3. **Given** that I am a user who has not signed up yet and
    - **When** I enter in the correct details to the sign up form
    - **Then** I will be logged in and see the logged in splash page.
1. **Given** that I'm a user that is not logged in yet, but has an account
    - **When** I enter in my correct credentials
    - **Then** I will be logged in and see any previously made characters on the logged in splash page.

## Logged In Splash Page/Character Sheet Viewing

As a **logged-in user**, I want to **see all the characters in EasySheets**, so that I can **access their information or edit them**.

### Questions
- What routes should we use for viewing all the characters?
    - Created character sheets will all be viewable on the root page after login, `/` route
- What will logged in users see when viewing the splash page?
    - Users will see a page with character cards that have an image of the character, the character name, and the character race/class combination.
- What will happen when the user clicks on a character card?
    - User will be directed to the `/characters/:characterId` route to see the character sheet
- How will users filter what character cards are shown?
    - The splash page will container a vertical options bar to filter based on tags, classes, and race.
- How will the user create a character?
    - The splash page, and navigation bar, will have a link to the `/characters/create` route, where users can create new characters.


### Acceptance Criteria

1. **Given** that I'm a logged in user
    - **When** I navigate to `/`
    - **Then** I will see any previously created characters represented in character cards with the newest first.
2. **When** I click on a filter from the left panel
    - **Then** I will only see character cards that pertain to that filter.
3. **When** I click on a character card
    - **Then** I will be redicted to that character's page of route `/characters/:characterId`.
4. **When** I'm on the `/`
    - **Then** I will see a "Create Character" button.
5. **When** I click on the "Create Character" button
    - **Then** I will be directed to the `/characters/create` route.


## Character CRUD
As a **logged-in user**, I want to be able create, edit, and delete character sheets.

### Questions
- How will the user create characters?
    - The user can use the navbar to navigate to the `/characters/create` route or navigate to it via the button on the splash page.
- What will be on the `/characters/create` route?
    - The route will have a form with all the required information to fill out in a streamlined manner. First will be the basic information such as name, race, and class.
- How will stats be determined?
    - Stat scores will be rolled and displayed at the top. There will be a reroll stats button as well. When the user moves to the stats section of the character creator then it will give a description of what each stat does as well.
- How can a user edit or delete a character?
    - From the home page the user can click on the character they want to enter and be navigated to the individual character page. Here there will be an edit and delete button for the character.
- Will users be able to upload a picture for the character?
    - Yes, images will be hosted with aws.


### Acceptance Criteria

1. **Given** that I'm a **logged-in user**
    - **When** I'm on the `/` page
    - **Then** there will be a create character button in the navbar on on the page.
2. **When** I navigate to the `/characters/create` page
    - **Then** I will see an array of 6 stat values at the top of the page and a form with questions pertaining to my character.
3. **When** I click reroll stats
    - **Then** I will see the array of 6 stat values at the top change.
4. **When** I fill out all options in the form and hit create
    - **Then** I will be redicted to the `/` route and see my new character created with the image I uploaded.
5. **When** I navigate to the `/characters/:characterId` page
    - **Then** I will see all the information about my character on my character sheet with an edit and delete button.
6. **When** I click the edit button on the `/characters/:characterId` page
    - **Then** I will be able to change the information within the character sheet.
7. **When** I click the delete button on the `/characters/:characterId` page
    - **Then** the character will be deleted and I will be redicted to the `/` route, no longer seeing the character I deleted.

## Character Level Up

As a **logged in user** I want to be able to level up my characters so they can grow with the game.

### Questions
- Where will the user level up a character?
    - From the individual character route at `/characters/:characterId`.
- How will the user level up a character?
    - There will be a "Level Up" button on the character sheet page. Once this is clicked the character will be directed to the `/characters/:characterId/levelUp` route.
- What will the user see on this route?
    - The user will have a form that prompts ability, feature, and attribute choices that the character would gain on level up. This will edit the character once the level up has been saved after all the prompts have finished.


### Acceptance Criteria

1. **Given** I am a logged in user on a character sheet page
    - **When** I click the level up button
    - **Then** I am redicted to the `/characters/:characterId/levelUp` route.
2. **When** I get to said route
    - **Then** I am shown a form with choices appropriate to the class and level of the selected character.
3. **When** I finish answering all questions about the level up
    - **Then** I am redicted to the `/character/:characterId` route for said character and I can see the character's new level and changes.

## Search Feature for Spells, Features, and Equipment

As a **logged in user** I want to be able to look up information about any spell, feature, or equipment.

### Questions
- Where will the user be able to search for this information?
    - The navbar will have a search bar that queries the DnD 5E api and returns links to the result.
- What will happen when the user hits enter or clicks the search bar after typing into the search bar?
    - The text entered will search via the api query and the drop down of what they are searching for. The user will be directed to the search results at the `/search/:category/:searchQuery` route.
- How will the search results be displayed?
    - The search results will be displayed with links to each individual page for the information.
- What happens when the user clicks on a search result?
    - The user will be directed to the `/information/:category/:id` route.
- What will the user see on this route?
    - This route will contain a simple card with the title of the information being displayed a description. For example: `/information/features/action-surge-1-use` will have a title of "Action Surge 1 Use" and give a description of what the Action Surge ability does.


### Acceptance Criteria

1. **Given** I am a logged in user on and on the splash page
    - **When** I enter in "rage" in the search bar, select feature, and click search
    - **Then** I am directed to the `/search/:feature/:rage` route.
2. **When** I get to said route
    - **Then** I am shown a list of features that include the characters "rage".
3. **When** I click on one of the results
   - **Then** I am directed to an information page where I get a description of what rage is, which would be locationed on `/information/features/rage`.

## Character Tags

As a **logged in user** I want to be able to sort my characters by tags, such as their class, race or a custom tag I put on.

### Questions
- What tags will be available for characters?
    - Characters tags will include classes and race by default and the user will be able to create their own custom tags.
- How can the user filter via tags?
    - On the splash page there will be a menu to filter characters by tags.
- What happens when the user clicks on a filter?
    - The characters displayed will switch to only characters that have that tag.
- How will the user add tags to characaters?
    - The user will have the option when creating the character and also there will be an add tag button the character page.


### Acceptance Criteria

1. **Given** I am a logged in user
    - **When** I am on the splash page
    - **Then** I can see the tag filter component.
2. **When** I click on a specific tag
    - **Then** I am only shown characters with that tag.
3. **Given** I am a logged in user
    - **When** I am on the character creation page
    - **Then** I am given an option to add tags at the end of the character creation process.
4. **Given** I am a logged in user
    - **When** I am on the invidual character page
    - **Then** I can see a button to edit tags for that character.
5. **When** I click the edit tags button
    - **Then** I can add or delete character tags.

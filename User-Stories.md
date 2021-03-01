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
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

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
   - The user will have a form that prompts ability, spell, and feature choices that the character would gain on level up. This will edit the character once the level up has been saved after all the prompts have finished.


### Acceptance Criteria

1. **Given** I am a logged in user on a character sheet page
   - **When** I click the level up button
   - **Then** I am redicted to the `/characters/:characterId/levelUp` route.
2. **When** I get to said route
   - **Then** I am shown a form with feature choices appropriate to the class of the selected character.
3. **When** I finish answering all questions about the level up
  - **Then** I am redicted to the `/character/:characterId` route for said character and I can see the character's new level and changes.


## Character Level Up

### Questions
- Where will the user level up a character?
   - From the individual character route at `/characters/:characterId`.
- How will the user level up a character?
   - There will be a "Level Up" button on the character sheet page. Once this is clicked the character will be directed to the `/characters/:characterId/levelUp` route.
- What will the user see on this route?
   - The user will have a form that prompts ability, spell, and feature choices that the character would gain on level up. This will edit the character once the level up has been saved after all the prompts have finished.


### Acceptance Criteria

1. **Given** I am a logged in user on a character sheet page
   - **When** I click the level up button
   - **Then** I am redicted to the `/characters/:characterId/levelUp` route.
2. **When** I get to said route
   - **Then** I am shown a form with feature choices appropriate to the class of the selected character.
3. **When** I finish answering all questions about the level up
  - **Then** I am redicted to the `/character/:characterId` route for said character and I can see the character's new level and changes.

### **User Story 1: Login**
As an unauthorized user, I want to be able to login to the website, so that I can access my information.

1. Will the user enter a username or an email address to login?
* User will login with an email 

2. What routes should we use for login?
* The user will login at the ```/login``` route

3. Where should the user be redirected after login?
* The user will be redirected to the home page with a new session.

4. What happens if the user doesn't exist yet?
* Redirect to the signup page. 

5. What happens if the user enters the wrong password?
* Display the message "Login failed for the provided username and password"

6. Should this route include allowing a user to reset their password?
* No current password reset feature.

7. Should logging in use session-based or use token-based authentication?
* Session-based authentication. 

8. How long should the user session last?
*  30 minutes of inactivity or the window is closed.

9. How can I log out?
* Once the user is logged in, there will be a logout button in the navbar that will end the session.

### **User Story 2: Register**
As an unauthorized user, I want to be able to register as a user for job_quest, so that I can log in.

1. What information are we collecting from the user?
* We are collecting the first name, last name, email and password.

2. What does the UX look like? What does the form look like? How simple is it?
* A simple sign up form 

3. Where should the user be redirected after signup?
* User should be redirected to the user home page with a logged-in session.

4. What happens if the user has signed up previously? (what makes a user unique?)
* The user would not be allowed to use an existing email.

5. What are the password requirements?
* Must have one special character, one digit, one capital letter, and one lowercase letter, and be at least 7 characters long.

6. What happens if the user's password isn't strong enough?
* Display a message that indicates the password does not fulfill the strength requirements.

7. Do we need a confirmation email?
* No, but users will need to confirm their password.

8. What data do we need to store?
* First name, last name, email, bio and hashed password.

### User Story 3: Character Creation
As an authorized user I want to be able to create a playable character that will I will get to upgrade and progress with.

1. Where on the site can I create a character?
* The initial log in will redirect users to a character creation page. This page will always be available on a side navbar.

2. How many characters can a user have?
* As many as they want to make. 

3. Can characters be deleted?
* They can be deleted.

4. What features can characters access?
* They can access inventory page, home map page, and their individual profile page.

### User Story 4: Profile 
1. What is the profile page? 
* The main page where you can see a characters stats, level, and character avatar. 

2. Where can I find the profile information?
* It will be available on any page through a side navigation bar. 

### User Story 5: Inventory Page
1. What is on the inventory page?
* The inventory page will display items collected through your adventure. 

2. Can a user access their inventory page?
* The inventory page will be accessible through a side navigation link.


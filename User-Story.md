**Main Pages and User Stories for Initial Features**

### 1. Home Page

**User Story**: As an unregistered user visiting the website, I want to understand the platform's purpose and how it can help me.

- When I am on the home page, I would like to see a concise introduction, a "Sign Up" button and "Log In Button", and an overview of the main features for buying and selling private shares for 3 different roles.

### 2. Log in

User Story:  When I lands on the login page, I am asked to input my email and credentials.

- Validation error will shows up next to the input box if that's not an email or the password is incorrect
- offer 1 demo user login
- offer a link direct back to the sign up page
- once successfully signed up, direct to landing page

### 3. Sign Up Page

- Validation error will shows up next to the input box if that's not an email or the password is less than 8 characters, or the password doesn't match the confirm password
- once successfully signed up, direct to landing page

### 4. Landing Page

- As a user, I am landing to a page with all available instruments and can use the pagination at the bottom to switch to next page
- There's a search bar at the navigation bar on the top, where I can type in a company name to find the specific company detail page

### 5. Instrument Detail Page

- while at the landing page, I can click on an instrucment and get to this instrument detail page, or by using the serach bar
- If I am an issue of the instrument representing the company, there's a approval panel on the top showing outstanding bid-ask offers, and there's buttons for me to approve  or reject, when clicking confirm, there will be a modal window pops up to confirm; if there' no outstanding item, it will show text description instead;  there's also the company info box at the bottom(see below)
- if I am NOT an issuer of the instrument, I will see the company info box on the top( which shows the name, a short description, and current outstanding bid and offer items , there's a chart showing the historical prices for this company ； there's another box at the bottom , buy switching the role using the toggle, a user can create list for selling or choose from a dropdown menu to select existing listing and bid on that ( this section will not appear if a user is the issuer of that instrucment)

### 6. Profile Menu

- there's text on the top to show the user firstname , and the current balance 
- there's a profile button with options to Log out, go to user Dashboard, and go to issuer panel

### 7. Dashboard Page

- On the top, there's  User Transaction Status box, where the users' all transactions, including both settled and open ones. For the open ones, there will be 2 buttons on the right, "update" &"cancel"
- In the middle, the user can add fund or withdraw funds 
- On the bottom, the user can create new listings and upload legal documents

### 8. Issuer Panel Page

- If the user is not an existing issuer yet, show the text and a "become issuer" button ; an alert shows " you've become an issuer. Identity verification feature is coming soon" ; then directed to a form to create a new instrument
- If the user is an existing issuer,  there's a box on the top that allows user to add new instrucment, update existing instrument, and delete existing instrument ; then there's an approval panel in the middle ( same as the Instrument Detail Page for an issuer) ;  at the bottom, there are all historical transactions related to this company listed.




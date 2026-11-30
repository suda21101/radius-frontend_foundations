# Task 4: HTML Forms and User Input

## 1. Registration Form

I created a student registration form using HTML.

The form collects:
- Full name
- Email address
- Phone number
- Date of birth
- Age
- Username and password
- Preferred learning mode
- Course selection
- Additional interests
- Additional information

## 2. Form Validation

I used HTML validation attributes:

- `required`: Makes a field mandatory.
- `minlength`: Defines the minimum number of characters.
- `maxlength`: Defines the maximum number of characters.
- `type="email"`: Checks email format.
- `pattern`: Defines an accepted input format.
- `min` and `max`: Define allowed values.

## 3. Form Testing

| Test | Field | Expected Result | Actual Result |
|---|---|---|---|
| 1 | Empty required fields | Browser prevents submission | To be completed |
| 2 | Invalid email | Email validation warning | To be completed |
| 3 | Short full name | Minimum length warning | To be completed |
| 4 | Invalid username | Pattern validation warning | To be completed |
| 5 | Age outside range | Range validation warning | To be completed |
| 6 | Short password | Minimum length warning | To be completed |
| 7 | Unchecked agreement | Required-field warning | To be completed |
| 8 | Valid required information | Browser allows submission attempt | To be completed |

## 4. GET and POST Methods

GET sends form information through the URL. It is commonly used for search forms.

POST sends form information in the request body. It is commonly used for registration and submitting sensitive information.

I created a GET search form and observed the search value in the browser URL.

## 5. Submit, Reset, and Button

- Submit sends the form data.
- Reset restores form controls to their initial values.
- Button creates a general clickable button and does not submit a form by default.

## 6. Why Browser Validation Is Not Enough

Browser validation improves the user experience, but it can be bypassed. A website must also validate and sanitize submitted information on the server.

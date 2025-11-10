# Week 5 RPA Independent Project - Email Extraction & Automation

## Project Overview
This project contains three automation challenges focused on extracting email addresses from user input and sending automated email notifications.

## Challenges

### Challenge #1: Extract Email Without RegEx
Extracts an email address from a user-provided sentence using string manipulation methods (indexOf, lastIndexOf, Substring).

**How it works:**
1. Prompts user to enter a sentence containing an email address
2. Uses string methods to locate the '@' symbol
3. Extracts characters before and after '@' to get the complete email
4. Sends a notification email to the extracted address

**Input Example:** "Please contact me at john.doe@example.com for more information"  
**Output:** john.doe@example.com

### Challenge #2: Extract Email Using RegEx
Extracts an email address from a user-provided sentence using Regular Expressions.

**How it works:**
1. Prompts user to enter a sentence containing an email address
2. Uses regex pattern `[\w\.-]+@[\w\.-]+\.\w+` to match email format
3. Extracts the email address from the match
4. Sends a notification email to the extracted address

**Input Example:** "You can reach our support team at support@company.com"  
**Output:** support@company.com

### Challenge #3: Email Notification
Both workflows send an automated email to the extracted email address notifying the recipient that their email has been successfully extracted.

**Email Template:**
- **Subject:** Email Extraction Notification
- **Body:** Custom message informing the recipient about the extraction

## Project Structure
```
Week5-Project/
│
├── Challenge1/
│   └── Main.xaml          # Email extraction without RegEx
│
├── Challenge2/
│   └── Main.xaml          # Email extraction with RegEx
│
└── README.md              # This file
```

## Technologies Used
- UiPath Studio
- Activities: Input Dialog, Assign, Matches (RegEx), Send SMTP Mail Message, Message Box

## Variables Used
- `userInput` (String) - Stores the sentence input from user
- `extractedEmail` (String) - Stores the extracted email address
- `emailMatch` (System.Text.RegularExpressions.Match) - Stores regex match result (Challenge #2)

## Email Configuration
To run this project, you need to configure SMTP settings:
- **SMTP Server:** smtp.gmail.com (or your email provider)
- **Port:** 587 (TLS) or 465 (SSL)
- **Enable SSL:** Yes
- **Email:** Your email address
- **Password:** App password (for Gmail) or regular password

## How to Run
1. Clone this repository
2. Open the project folder in UiPath Studio
3. Configure SMTP mail settings with your credentials
4. Run Challenge1 or Challenge2 workflow
5. Enter a sentence containing an email address when prompted
6. Check that the email was sent successfully

## Prerequisites
- UiPath Studio installed
- Valid email account with SMTP access enabled
- Internet connection for sending emails

## Sample Test Cases
| Input Sentence | Expected Email |
|----------------|----------------|
| "Contact me at test@gmail.com" | test@gmail.com |
| "My email is john.doe@company.co.uk" | john.doe@company.co.uk |
| "Reach out to support_team@example.org for help" | support_team@example.org |

## Learning Outcomes
- String manipulation in UiPath
- Regular Expressions for pattern matching
- Email automation using SMTP
- Variable management and data flow
- User input handling

## Author
[Your Name]

## Date
[Current Date]

## Course
RPA Journey - Week 5 Independent Project
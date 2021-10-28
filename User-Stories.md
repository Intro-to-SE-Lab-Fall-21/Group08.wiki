Any stories with # means that an issue exists to refer to.

Points are assigned based on the required effort needed to complete the user story. 
- 1: At least one person is needed to implement the solution. 
- 2: At least two people are needed to implement the solution. 
- 3: At least three members are needed implement the solution.

## Issues

### Login for the first time
- Issue: [#6](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/6)
- Description: As new user for the email client, I want to able to login into my email account so that I can look at my emails. 
- Points: 3
- Risks:
  - The email client would need to know which mail server to connect using user's email address.
  - Maintaining a list of mail servers can take time and effort.
- Priority: High

Steps for acceptable criteria
1. Enter email address
2. Enter password
3. Login
4. Be redirected to the inbox

### Browsing through emails
- Issue: [#10](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/10)
- Description: As an user, I want to see my emails with subject and some text so that I can know which email that I am looking for.
- Points: 1
- Risks:
  - The email client would need to handle changes to the user's mailbox including additions and removals.
- Priority: Medium

Steps for acceptable criteria
1. Be shown messages
2. Press load more messages
3. Be shown more messages

### Writing new email
- Issue: [#7](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/7)
- Description: As an user, I want to be able to write an new email so that I can write anything that I want.
- Points: 3
- Risks:
  - The user might want fancy writing features such as headings, fonts, font sizes, and so on.
- Priority: High

Steps for acceptable criteria
1. Go to page where to write a new email
2. Use fancy editing features such as bold and so on
3. Be shown the fancy text using the editing features
4. Send an email with fancy text to themselves or someone else
5. Find out if the sent email does contain the fancy text

### Attaching documents to drafts
- Issue: [#9](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/9)
- Description: As an user, I want to attach documents to my email drafts before sending it so that I can send documents to other people.
- Points: 1
- Risks:
  - Attaching documents to a message would require knowledge about parts of a message.
  - Users would want to attach multiple files on a single draft.
- Priority: High

Steps for acceptable criteria
1. Attach document
2. See some indication that the document is attached
3. Send an email to themselves with attachment
4. See an email with attachment that they send themselves

### Editing email drafts
- Issue: [#8](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/8)
- Description: As an user, I want to edit my email drafts so that I can make any changes to my drafts.
- Points: 3
- Risks:
  - Edit the draft could mean some fancy fonts and headings.
- Priority: Low

Steps for acceptable criteria
1. Use some fancy draft editing features such as bold
2. Send email to themselves
3. Check the email with fancy text

### Logout
- Issue: [#17](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/17)
- Description: As new user for the email client, I want to able to login into my email account so that I can look at my emails.
- Points: 1
- Risks:
  - The application should clear user information since it contains sensitive information.
- Priority: High

Steps for acceptable criteria
1. Press the logout button
2. Be taken to the login screen

### Searching emails
- Issue: [#37](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/37)
- Description: As an user, I want to be able to search emails in my inbox so that I can find an email that I am looking for.
- Points: 1
- Risks:
  - Search criteria can be extremely broad.
- Priority: High

Steps for acceptable criteria
1. Enter some text into the search bar
2. Be shown the results whether the results are empty or not

### Forwarding emails to other users
- Issue: [#39](https://github.com/Intro-to-SE-Lab-Fall-21/Group08/issues/39)
- Description: As an user, I want to forward emails to other users so that other users can get forwarded emails from me.
- Points: 2
- Risks:
  - Requires knowledge of how to fetch email and grab information from a fetched email to be used in forwarding message.
- Priority: High

Steps for acceptable criteria
1. Be taken to page where to forward the message
2. See the subject containing the original message's subject with indication of forward such as "Fwd: <original subject>"
3. See the body content copied from the original message
4. Be able to edit the subject, to, and body.
5. Send the email to themselves
6. Check the email and see the content

## Drafts

### Searching emails by title
As an user, I want to search emails by the title so that I can find an email with specific title.

### Searching emails by sender
As an user, I want to search emails by the sender so that I can find an email with sender's name.

### Searching emails by date range
As an user, I want to search emails by date range so that I can find an email within the date range.

### Searching emails by combination of two or more filters
As an user, I want to search emails using combination of two or more filters so that I can filter my emails and find an email that I want.

### Open the drafts folder
As an user, I want to open a draft folder so that I can see my drafts.

### Open the deleted folder
As an user, I want to open a deleted emails folder so that I can see my deleted emails.

## Archive

# Testing Outback Nursery home page
## Quality Assurance Testing 
### 1. Navigation
![Homepage navigation test result](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/navigation-test.png)
* The URLs listed were checked manually and no issues were found.

### 2. Functionality
* The form submission was not working well during the test. I changed the link set in the action attribute to coming-soon.html to fix this issue.
* For the modals functionality, no any pop-ups or dialog boxes are used on the homepage. However, the notice section added to display on the top of the homepage works well.
* The hover states for all the elements are consistent.

### 3. Content
* There are no spelling mistakes in the added content.
* The images are accurately placed in relation to the page content.

### 4. Brand consistency
I have tried making the site design as consistent as possible. Initially, the Contact section on the homepage had a dashed divider to create a sense of visual separation between the contact details and the contact form. However, this design element was not used with any of the other homepage sections which can give site user a feel of introducing a new design element on the website. To stick to the design consistency, I removed this design element from the Contact section.

## HTML and CSS code validation
### 1. HTML Validation Results
**Before:**
<br><br>
![HTML Validation Result before correction](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/html-validation-result-before.png)
<br><br>
**After:**
<br><br>
![HTML Validation Result After correction](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/html-validation-result-after.png)
* There was a space character present in the mailto: URL scheme before the email address, which was causing the error. I removed the spacing to fix the issue.

### 2. CSS Validation Result
![CSS Validation Result](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/css-validation-result.png)
* No issues were detected in the added CSS styles.

## Performance testing
### 1. Testing Result for mobile screen
![Performance testing result for mobile screen](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/performance-result-mobile.png)

### 2. Testing Result for desktop screen
![Performance testing result for desktop screen](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/performance-result-desktop.png)

### Accessibility testing 
**Before:**
<br><br>
![Accessibility Report before](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/accessibility-report-before.png)
<br><br>
**After:**
<br><br>
![Accessibility Report after](https://github.com/nic-dgl309-2024WI/design-system-alinaghale88/blob/main/images/accessibility-report-after.png)
<br><br>
There were mainly two accessibility concerns for the Outback Nursery homepage. 
* The contact form added was missing labels.
* The social icons and decorative icons used were not labeled for the screen reader users. 

To fix this issue, I made the following changes:
* Associated each input field with a label element.
* Added aria-label attribute for the social links and decorative icons to provide meaningful labels for screen reader users.
* Set aria-hidden="true" for the icon element to indicate that the icon itself is decorative and should be ignored by assistive technologies.
* Added textual representation of the social media platforms for screen readers.
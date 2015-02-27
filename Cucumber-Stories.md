Feature: Password reset

As a volunteer, in order to always have access to my account, I would like to be able to reset my password. <br>
Background: user has created username and password and security questions <br>
	| username    | password | Question_1       | Answer_1 | Question_2          | Answer_2 |<br>
	| DK_tracking | dkdk15   | What is my name? | DK       | What are you doing? | Tracking |<br>

And I am on Reset Password Page<br>

Scenario: change password with security questions<br>
	Given I filled in the information on the page<br>
	And I submit
	Then I should see a page about success in resetting my password<br>

Scenario: login with new password<br>
	Given I am on the login page<br>
	And I fill in my username and password<br>
	And I follow 'login'<br>
	Then I should be on the volunteer user page<br>

<hr>

Feature: Add user <br>
As a volunteer organizer, in order to manage my volunteers, I would like to be able to add a volunteer's information <br>

Scenario: add a user to be a volunteer<br>
Given I am on the Volunteer management page<br>
When I click on the 'add' button<br>
And I fill in the user information<br>
And I click on the 'submit' button<br>
Then I should see the user in my database<br>
And I should see the user on my Volunteering management page<br>

<hr>

Feature: Admin site template

As an administrator, in order to manage the surveys, I would like to navigate to administration pages <br>

Scenario: see admin options <br>
Given I am logged in as an admin <br>
Then I should see a link to the "Edit forms" page<br>
And I should see a link to the "Edit users" page<br>
And I should see a link to the "Survey statistics" page <br>

<hr>
Feature: Choosing form<br>

As a volunteer, in order to choose a form, I want to see a list of all forms.<br>

When I am on the page to choose a form<br>
Then I should see list of forms<br>
And I can click on one of the forms<br>
Then I am on the page to fill in the form we choose<br>

<hr>

Feature: Make a new form template<br>

As a volunteer organizer, in order to make surveys, I want to be able to customize the questions on the survey<br>

Given I am the admin<br>
And I am on the page of all existing forms<br>
Then I can click one of the forms<br>
Then I can edit the form I choose<br>
Then I can save the updated form<br>
Then we should be at the page of all existing forms<br>
Then we should see the updated form in the list<br>
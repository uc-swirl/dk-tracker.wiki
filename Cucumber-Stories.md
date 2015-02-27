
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

Given I am on the Volunteer management page<br>

Scenario: add a user to be a volunteer<br>
	When I click on the 'add' button<br>
	And I fill in the user information<br>
	And I click on the 'submit' button<br>
	Then I should see the user in my database<br>
	And I should see the user on my Volunteering management page<br>
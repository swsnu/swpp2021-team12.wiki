# Project Abstraction

 MeetHub is the place where people get together. Everyone in MeetHub can share their space to hang out, or gather people who have the same purpose.   
    First, you can share your room with your friends. Make or join a club, and register your room. It will appear on the map and club members can make a reservation for hanging out with you. At the same time, you can also find your friend’s room and do the same things.   
    Second, you can find your mates on MeetHub. For example, you may want to order a delivery food. If you live alone, the delivery fee and lowest-price for an order are very burdensome. Then you can gather your mates like you on MeetHub. Make a meeting and let other people around you find your meeting on the map. Not only for delivery, but also for whatever you wanna share together, you can make an ‘offer’ to gather your mates.   

# Document Revision History
	Rev. 1.0 2021-10-15 - initial version
    Rev. 1.1 2021-10-24 - Updated UI
    Rev. 1.2 2021-10-30 - Updated Sign in & up user story; Maintaining session. Blocking user not signed_in
                          Created Quit meeting user story; QUIT the meeting already joined
    Rev. 1.3 2021-11-12 - Add My Profile & Edit story; 

# Customer

For those who want to invite one’s friends. It can be a place for a party, or a one-day bed place for you.   
For those who don’t want to eat alone.   
For those who want to dine with someone who can be your friend.   
For those who just want people to share, hangout with, etc.    

# Competitive Landscape

 There are already several meeting services, like Tinder, Naver Band, Somoim.  All of them are mainly focused on friendship. We focus on the people’s ‘needs’. There are several problems that only some strangers can solve. If you want to eat sushi, which is too expensive to eat alone but your friends don’t like, how could you eat it? The answer is simple: eat with someone who likes it. The answer might be simple, but implementing it is somewhat different. MeetHub can provide solutions for those problems. Just make a ‘bubble’ on a map, which we call ‘Meeting’. You can just look around, you can see a lot of meetings going on nearby. You can gather people, make a club for a common objective. Our goal is to provide people to other people, a simple but not easy-to-get solution for our daily problems. Of course, friendship is one of them. It’s hard to decide where to hang out with your friends every time. You can register your room and let them know that they can come and hang out. MeetHub is not just for meeting strangers. 

# User Stories
```
Feature: Sign up - Sprint 2   
Actors: User who wants to gather people   
	Precondition: User is not Registered   
	Trigger: User clicks on the “SIGNUP” button.   
	Scenario:   	
The page goes to the new “SignUp” page and gets an email and password.   
User fills out the blank and clicks the “CONFIRM” button.   
	Exception:    
The user does not fill out all input fields.   
The user inputs invalid email.   
The length of the password exceeds max length.   
The user is already logged in.   
	Acceptance Test:   
		User fills out all the input fields and clicks on the “CONFIRM” button   
		Then the user should see “You are Registered” and go to “SignIn” page   
```
```
Feature: Sign in - Sprint 2   
Actors: User who is registered but not logged in   
	Precondition: User is not logged in   
	Trigger: Go to any pages   
	Scenario:   
User fills out the email and password input area and clicks on the “SIGNIN” button.   
	Exception:    
The user does not fill out all input fields.   
The user inputs invalid email or password.   
The user is logged in now.   
	Acceptance Test:   
User fill out all the input fields and click on the “SIGNIN” button   
Then the user should go to “MainPage” page   
```
```
Feature: Blocking user not signed-in - Sprint 2   
Actors: User who is not logged in but trying to access other pages.   
	Precondition: User is not logged in     
	Trigger: Go to any pages   
	Scenario:   
Alert appears saying "You are logged out; Please log in first to enjoy MeetHub" like message.   
User should be sent back to the sign in page.   
	Exception:    
Another log in session is found by trash cookie.     
	Acceptance Test:   
Make sure user is logged out by signing in and clicking log out button.   
Try to go to main page. User should see alert and go back to sign in page.   
```
```
Feature: Maintaining Sign in - Sprint 2   
Actors: User who is logged in.  
	Precondition: User is logged in     
	Trigger: Refresh page    
	Scenario:   
Logged in user refreshed the page and find out session is maintained.    
	Exception:    
Session is expired.   
Program considers a user is not logged in as the session information is coming late.   
	Acceptance Test:   
User Log in by one's account    
Then the user refreshed the page.   
User should find out the log in session is maintained.     
```
```
Feature: Register your room - Sprint 3   
Actors: User who want to invite some people   
Precondition:    
The host must have his or her own room.   
The host has to be logged in.   
Trigger: The host clicks on the “REGISTER” button on “MyRoom” page   
Scenario:      
The host can set the title of the room.   
On the calendar, the host can choose the date when he or she wants to share the room.   
The host can write a description of the room. Also the host can state the capacity of the room which depends on the size of the room.   
On the “ACCESS SCOPE” button, the host can decide which club members can access the room, and on the “ADDRESS” button, the host can set the address of the room by using a map.   
Exception:   
The host does not fill out the title field.   
The host set the invalid address.   
Acceptance Test:   
The host must fill out the title field and set the valid address   
When the host clicks on the “CONFIRM” button   
Then the host should see “Register Success”   
```
```
Feature: Share your room - Sprint 3   
Actors: User who already registered one’s own room.   
Precondition:    
The user has to be a registered user and logged in.   
The user has to have a registered room.   
A user has made a request to the user’s room.   
Trigger: User clicks on “MY ROOM” button of “MyProfile”   
Scenario:   
The user can toggle the day on the calendar, available or not.   
The user can edit the title and description of the room.   
The user can accept or refuse the request.   
The user can delete the room.    
	Exception:   
In the “MyRoomEdit” page, the user clicks on the “CONFIRM” button with some empty input area.   
The request is cancelled before the user clicks on the “ACCEPT” button or “REFUSE” button in the “MyRoomPending” page.   
The user accepted the request of the not available day (Full of capacity or the user toggled to not available)   
	Acceptance Test:   
When the user clicks on the “EDIT” button, the user should go to the “MyRoomEdit” page.   
When the user clicks on the day, it should change its availability.   
Given an edited title or description or capacity in the “MyRoomEdit” page, When the user clicks on the “CONFIRM” button, then the user should return to the “MyRoom” page with changed values.   
When the user clicks on the “PENDING REQUEST” button, the user should go to the “MyRoomPending” page.   
When the user clicks on the “ACCEPT” button or “REFUSE” button of a request, then the request should be accepted or refused. If accepted, the information(time, number of people) of the date in the calendar should be changed.   
When the user clicks on the “DELETE” button, then the room information should be deleted.   
```
```
Feature: Find shared room and make a reservation - Sprint 3   
Actors: User who wants to go to a shared room.   
Precondition:    
The user has to be a registered user and logged in.   
The user and the host of the room have to belong to the same club.      
Trigger:    
The user clicks on the shared room on the map of “MainPage” page   
The user clicks on the shared room on the “MyProfile” page of the other user accessed by the “ClubDetail” page.   
Scenario:   
The user goes to the “RoomDetail” page   
The user can see the calendar and click on the day when user wants to make a reservation   
The user can make a review comment for the room.   
The user can delete a comment that he or she writes.   
	Exception:   
The user clicks a day to make a reservation, but the other user already did it before it was done.   
The user sends a request with an empty input.   
The day changed to be not available before the user sends a request.   
	Acceptance Test:   
When the user clicks on the available day on the calendar, input request content and select the time, then the user should send a request to the room owner.   
Given an input comment, when the user clicks on the “CONFIRM” button, then the comment should be posted.   
When the user clicks on the “DELETE” button, then the comment should be deleted.   
```
```
Feature: Take a look for my profile - Sprint 3   
Actors: User who want to see ones profile     
Precondition:    
The user must be logged in.     
Trigger: The host clicks on the "My Page" button on the header.        
Scenario:      
The user can only see the profile.     
Profile consists of name, email ,self intro, photo.     
Exception:      
The user is not logged in(or expired)   
Acceptance Test:   
The user must be logged in properly.   
When the user clicks on the “My Page” button on the header    
Then the user should see ones profile.       
```
```
Feature: Edit my profile - Sprint 3   
Actors: User who want to edit ones profile     
Precondition:    
The user must be logged in.     
Trigger: The host clicks on the "Edit" button in the my page.        
Scenario:      
The user can see the profile with default value.       
Profile consists of name, email ,self intro, photo.
Photo and self intro are not set initially.     
Exception:      
The user is not logged in(or expired)
The user tries to upload wrong photo   
Acceptance Test:   
The user must be logged in properly.   
When the user upload proper image(png/jpg/jpeg under 3MB)    
Then the user should see the image uploaded.
When the user click confirm button
Then the user should go back to My Page and see modified profile
```
```
Feature: Create Meeting - Sprint 2   
Actors: The user who wants to create a meeting.   
Precondition: The user has to be logged in.   
Trigger: The user clicks on the “CREATE MEETING” button on the “MainPage”.   
Scenario:   
The user can write the title, content, and maximum number of the meeting.   
The user can attach Tags for the meeting.   
The user can set the scope of the meeting.   
The user can set the location of the meeting.   
Exceptions:    
The user does not fill out all fields to create the meeting.   
The user does not set a valid address.   
Acceptance Test:   
Given the user has fill out title and content properly and set a proper scope and valid location   
When the user clicks on the “CONFIRM” button   
Then the user should see “Meeting has been created”   
```
```
Feature : Join a Meeting - Sprint 2   
Actors : User who want to join a meeting   
Precondition : User has to be logged in, not belongs to the meeting   
Trigger : User clicks on the “JOIN” button in the “MeetingDetail” page or in the Pop-up of one of the “MainPage” page bubbles.   
Scenario :    
In the Meeting Detail Page or in the Pop-up of the main page’s bubble, it displays title, description, and “JOIN” button.   
Clicking the “JOIN” button makes the user join the meeting.   
	Exceptions:   
Two users try to join a meeting at the same time but the meeting can only accept one of them.   
A user tries to join a meeting but the host deletes the meeting at the same time.   
A user tries to join a meeting but the meeting expires at the same time.
	Acceptance tests:   
When multiple requests are coming almost at the same time, the backend server should list them in a proper order.   
When a user tries to join a deleted or expired meeting, user should be warned as “This meeting is closed”   
```
```
Feature : Quit a meeting - Sprint 2
Actors : User who want to quit a meeting
Precondition : User has to be logged in, already joined the meeting
Trigger : User clicks on the "QUIT" button in the "MeetingDetail" page or in the Pop-up of one of the "MainPage" page bubbles.
Scenario :
In the MeetingDetail page or in the Pop-up of the MainPage's bubble, it displays title, description, and "QUIT" button.
Clicking the "QUIT" button makes the user quit the meeting.
Exceptions:
A user tries to quit a meeting but the host deletes the meeting at the same time.
A user tries to quit a meeting but the meeting expires at the same time.
Acceptance tests:
When a user tries to quit a deleted or expired meeting, user should be warned as "This meeting is closed"
```
```
Feature : Search Meetings - Sprint 2   
Actors : User who want to search meetings   
Precondition : User has to be logged in   
Trigger : User click the “FILTER” button in the Meeting List Page   
Scenario :    
In the Meeting List Page, it displays whole meeting lists nearby and a “FILTER” button.   
Clicking the button makes a pop-up. It contains 3 fields; Location, Time, and #Tag. By adjusting each field and clicking the “CONFIRM” button, the page filters the list of meetings as the user wants.   
	Exceptions :    
There is no meeting fulfilling the filter requirements.   
	Acceptance tests :    
If there is no meeting fulfilling the filter requirements, the result of the search should be an empty list of meetings.   
```
```
Feature: Create a Club - Sprint 4   
	Actors: User who want to make a club   
	Precondition: User has to be registered be logged in   
	Trigger: User clicks on the “CREATE CLUB” button in “ClubList” Page   
	Scenario:   
The page displays title and description input.   
After writing a title and description then click the “CONFIRM” button, go back to the “ClubList” page.   
	Exceptions:    
The user does not fill out all fields.   
If the same club title exists.   
	Acceptance tests:   
Given the user has filled out all the required fields and the title is a unique one.   
When the user clicks on the “CONFIRM” button   
Then the user should see “New Club successfully created.”   
```
```
Feature: Manage a Club - Sprint 4   
Actors: User who is a host of the club   
Precondition: User already made a club, and there are some join requests.   
Trigger: User clicks the title which the user wants to manage in the “ClubList” page.   
Scenario:   
The page displays current state of the club(title, description, current members)   
Host can see the current pending request list, then can accept or refuse each request.   
Host can kick the member of the club.   
Host can save all  the changes.   
Host can delete the club.   
	Exceptions:   
The user does not fill out all fields(title, description).   
	Acceptance Test:   
Given the host has filled out all fields and saved, then the host can see “Successfully Changed”.   
When the host clicks on the “PENDING APPLICANT” button, moves to “ClubPending” page then clicks on the “ACCEPT” button on the “user A” and go back to “ClubEdit” page by clicking the “BACK” button.   
“user A” should be added to the member list.   
When the host clicks on the “KICK” button on the “user B” in the member list, “user B” should be deleted from the member list.   
After clicking the confirm button, the user should see “Successfully Changed.”   
Then access “ClubEdit” page one more time, click on the “DELETE” button then user should come back to the “ClubList” page, deleted club should not be shown.   
```
```
Feature: Join a club - Sprint 4   
Actors: The user who wants to join a club   
Precondition: The user has to be logged in, there are some clubs that the user hasn’t joined.   
Trigger: User clicks on the “SEARCH” button in the “ClubList” page, then moves to “ClubSearch” page   
Scenario:   
The page displays all club lists that the user hasn’t joined   
The user can filter the club by a search keyword   
The user can click on and access the “ClubDetail” page of one of the clubs that the user wants to join.   
The user can click on the member of the list and watch the pop up description.   
The user can click the “Join” button to send a request.   
	Exceptions: The club has been deleted while the user is searching on it.   
	Acceptance Test:   
In the “ClubSearch” page, given an input on search, when the user clicks on the “SEARCH” button, then the corresponding search result should be shown.   
When the user clicks on one of the clubs, then the user should go to the “ClubDetail” page of the club.   
In the “ClubDetail”, when the user clicks on the “Join” button, then a request for joining the club should be sent to the host of the club.   
```
# User Interface Requirements  
![image](https://user-images.githubusercontent.com/30401396/138564337-39b9fb8c-4d6b-4b60-bfe1-92416a258575.png)
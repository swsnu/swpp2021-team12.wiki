# Design and Planning

# Document Revision History
    * Rev. 1.0 2021-10-24 - initial version
    * Rev. 1.0.1 -Revision on minor typo
    * Rev. 1.1 2021-10-30 Revised Meeting Model; add time field. Backend Design; signup, signin, and signout to User model. Implmentation Plan; Profile& Rooms to Sprint 3,4. Clubs to 4,5. 
    * Rev. 1.2 2021-11-12 Add User Backend API for profile edit, profile image upload, and check signin.
    * Rev. 1.3 2021-11-27
        1. Update Backend API (delete unnecessary requests, add response format specification)
        2. Delete Photo model
        3. Update view (add /:id/ on ClubPendingPage)


# Members
Kang HwiHyun.   
Cha SeungBin.   
Lee EuiJin.   
Kim JunOh.   

# System Architecture

![image](https://user-images.githubusercontent.com/30401396/138563733-de3c39d6-c58a-4729-855a-aafbe2a0ebeb.png)




Total 21 views and 8 models.



## Model
Below is an E-R diagram of our model design.

![image](https://user-images.githubusercontent.com/30401396/138563908-dcb23fe6-436a-43dc-9728-64a1efbd2e3c.png)

Rectangle stands for entity set, diamond stands for relationship. Numbers on each line stand for mapping cardinality constraints. (a..b) means minimum is a, maximum is b. Each rectangle box contains its attributes, and underlined ones are primary keys.

Below is a relation schema diagram based on the E-R diagram above. It contains methods of each model.

![image](https://user-images.githubusercontent.com/30401396/140332128-6a929c65-19cf-4210-b2d6-bbde7cccd4fa.png)




## View

![image](https://user-images.githubusercontent.com/30401396/138563964-7f470eb7-d79f-40f2-ba6c-7a68978f745a.png)

1. Sign Up Page(‘/sign_up’).   
New user sign up.   
A user inputs email and password.   

2. Sign In Page (‘/sign_in’).   
A user sign in.   
Description about our service.   

3. Main Page(‘/main’).   
Show shared rooms and public meetings on the map.   
A user can create meeting by clicking “Create Meeting” button.   
A user can go to My Profile, My Meetings or My Club List by clicking corresponding button.   

4. Meeting List Page(‘/meeting’).   
Show list of meetings nearby.   
A user should see meetings one made are on top of the list.    
A user can filter meetings by location, time, tags.   
A user can set searching radius by location filter.   
A user can set time of meetings.    
A user can select tags.   

5. Meeting Detail Page(‘/meeting/:id’).   
Show the title, content, comments, current members of the meeting.    
A user can fill out comment input and can upload the comment by clicking the “CONFIRM” button.    
A user can see the other users’ brief profile by clicking the “USERNAME” button on comments.    
A user can join the meeting by clicking the “JOIN” button.    
If the user is already in the meeting, the “JOIN” button changes into “CANCEL” button, and the user can cancel attending the meeting by clicking the “CANCEL” button.    
A user can go back to the Meeting List Page by clicking the “BACK” button.    
If the user is an author of the meeting, one can see “AUTHOR NAME” and can edit and delete the meeting by clicking the “EDIT” button and “DELETE” button each.    
If the user is an author of some comments, one can edit or delete the comments by clicking the “EDIT” and “DELETE” button each.    

6. Meeting Create Page(‘/meeting/create’).    
A user inputs title, content, the maximum number of members of meeting.   
A user can choose tags.    
A user can determine access scope by clicking “Access Scope” button.   
A user can determine location by clicking “Location” button.   
A user cannot click the “Confirm” button with empty input space.    
A user can go back to the Meeting List Page by clicking the “BACK” button.    
A user can determine the time of the meeting by clicking the “TIME” button. A pop-up appears with a calendar. One can click each date button, and by clicking one of those, one can set time.    

7. Meeting Edit Page(‘/meeting/:id/edit’).   
Show the editable title, content and the maximum number of members of the room.   
A user can input title, content, the maximum number of members of meeting.   
A user can choose tags.   
A user can determine access scope by clicking “Access Scope” button.   
A user can determine location by clicking “Location” button.   
A user cannot click the “Confirm” button with empty input space.    
A user can determine the time of the meeting. Same thing with the Create Meeting Page.    
If there is any change in the meeting info and one tries to go back, a pop-up appears asking “Are you sure? Changes will be lost”. By clicking the “CONFIRM” button on the pop-up, one can go back.    

8. My Meeting List(‘/meeting/mylist’).     
A user can see the list of joined meetings.    
A user can cancel attending a meeting by clicking the “CANCEL” button.    
A user can go back to the Main Page by clicking the “BACK” button.    

9. Club List Page(‘/club’).     
Show list of clubs which the user created or joined.   
A user can edit information of the created club by clicking the club title.   
A user can access the details of a joined club by clicking the club title.    
A user can create a club by clicking the “CREATE” button.    
A user can see all clubs or search specific clubs by clicking the “SEARCH” button.    
A user can go back to the Main Page by clicking the “BACK” button.    

10. Club Detail Page(‘/club/:id’).    
Show the title, description and the members of the club.   
A user can see the member’s profile by clicking one of the members.   
A user can quit the club by clicking “Quit” button.   

11. Club Create Page(‘/club/create’).    
A user inputs the title and description of the club.    
By clicking the “CONFIRM” button, one can make a club. The button is disabled when the title or description of the club is empty.    
A user can go back to the Club List Page by clicking the “BACK” button.    

12. Club Edit Page(‘/club/:id/edit’).    
There are two inputs, club title and club description. They have the original title and description as initial value.    
A user can kick one of the club members by clicking the “KICK” button right next to the member’s name. When the user clicks the “KICK” button, a pop-up appears asking “Are you sure?”. By clicking the “CONFIRM” button of the pop-up, the user can confirm kicking.     
A user can see the profile of a member by clicking the member’s name button.    
By clicking the “PENDING APPLICANT”, a user can move to the Club Pending Page.    
By clicking the “DELETE” button, one can see a pop-up asking “Are you sure?”. By clicking the “CONFIRM” button on the pop-up, one can confirm deleting.    
By clicking the “CONFIRM” button, one can confirm the modification of the club.    
If there is any change in club info and one tries to go back, a pop-up appears asking “Are you sure? Changes will be lost”. By clicking the “CONFIRM” button on the pop-up, one can go back.    



13. Club Search page(‘/club/search’).   
Show all clubs the user didn’t join.    
A user can search clubs by keyword.    
A user can access the details of the club by clicking the title of the club.    
A user can go back to the Main Page by clicking the “BACK” button.    

14. Club Pending Page(‘/club/pending’).   
Show the list of users who requested to join the club.    
A user can see the simple information on the pop-up of the user by clicking the user.    
A user can accept the request by clicking the “Accept” button, or refuse it by clicking the “Refuse” button.    
A user can go back to Club Edit Page by Clicking “Back” button.   

15. My Profile Page(‘/mypage’).   
Show the photo, name, email, and self-introduction.   
By clicking the “PROFILE” button and “MY ROOM” on the sidebar, a user can go to My Profile Page and My Room Page each. This is common for all ‘/mypage/…’.     
By Clicking the “EDIT” button, a user can go to My Profile Edit Page and edit the information.    

16. My Profile Edit Page(‘/mypage/edit’).   
Show the photo, name, email, and editable self-introduction.   
By clicking the “FIND PHOTO” button, a user can choose a photo for the profile.    
By clicking the “DELETE PHOTO” button, a user can delete the photo.    
A user can input the self-introduction.    
By clicking the “CONFIRM” button, a user can confirm the edited content.    
By clicking the “BACK” button, a user can go back to the My Profile Page.    
If there is a change in photo or self introduction, clicking the “BACK” makes a pop-up appear asking “Are you sure? Changes will be lost”. By clicking the “CONFIRM” button on the pop-up, one can go back.    

17. My Room Page(‘/mypage/room’).   
If a user hasn’t registered a room, one can only see the “No room registered!” message and the “REGISTER” button.    
If a user has registered a room, one can see title, description, calendar, capacity.    
By clicking the “TOGGLE DATE” button of each date on the calendar, one can toggle whether the date is available or not. And by clicking the “PREV” and “NEXT” button, one can change the month of the calendar back and forth.    
By clicking the “PENDING REQUEST” button, one can move to the My Room Pending Page.    
By clicking the “EDIT” button, one can move to the My Room Edit.    
By clicking the “DELETE” button, one can see a pop-up asking “Are you sure?” and by clicking the “CONFIRM” button on the pop-up, one can confirm deleting.    

18. My Room Register Page(‘/mypage/room/register’).   
A user can register one’s own room.    
A user can input the title and description of the room.    
A user can toggle the state(default: unavailable) of the day by clicking the date of the calendar.    
A user can set the capacity of the people.    
A user can choose what clubs to open one’s room to the public by clicking the “ACCESS SCOPE” button.    
By clicking the “ADDRESS” button, a user can set the location of the room in the map.    
After setting all fields, a user can save the room info by clicking the “CONFIRM” button, or go back to the My Room Page by clicking the “BACK” button.    

19. My Room Edit Page(‘/mypage/room/edit’).   
There are 3 inputs, title, description, and capacity. Each has their original content as initial value.    
Same things with the “ACCESS SCOPE”, “ADDRESS”, “CONFIRM” button of the My Room Register Page.    
If there is any change in My Room info and one tries to go back, a pop-up appears asking “Are you sure? Changes will be lost”. By clicking the “CONFIRM” button on the pop-up, one can go back.    

20. My Room Pending Page(‘/mypage/room/pending’).   
Show the request list to shared room.   
A user can accept the request by clicking the “ACCEPT” button and refuse it by clicking the “REFUSE” button.    
A user can go to My Profile Page by clicking the “PROFILE” button.   
A user can go to My Room Page by clicking the “MYROOM” button.   
A user can go back to My Room Page by clicking the “BACK” button.   

21. Room Detail Page(‘room/:room_id’).   
Show the title, description, comments, and calendar which shows available dates.    
A user can make a comment by filling up a New Comment input and clicking the “CONFIRM” button.     
By clicking the “HOST NAME” button, one can see a brief description of the host.    
By clicking the “RESERVE” button on the calendar and filling up the following pop-up, one can make a reservation request to the host.    
By clicking the “BACK” button, one can go back to the Main Page.    
By clicking the “PREV” and “NEXT” button, one can make the month of the calendar go back and forth.    
By clicking any username on a comment, one can see a brief description of the user.    



# Controller

![image](https://user-images.githubusercontent.com/30401396/138564248-c9ebaf95-24f2-441e-8827-b481ee980316.png)


# Design Details

## Frontend Design

## Frontend Components

![image](https://user-images.githubusercontent.com/30401396/138564114-bb5b25c4-35e4-4da4-9dbc-3d635eb4f7bd.png)
![image](https://user-images.githubusercontent.com/30401396/138564136-f9165e2f-5ffe-4d99-8738-ffc89ffb6190.png)

##  Frontend Algorithms

### Components


1. Sign Up Page(‘/sign_up’).   
onClickConfirmButton(username:string, password:string) : check whether inputs of email and password, and call ‘/signup’ API.   
onClickSignInButton() : redirect to sign in page.   

2. Sign In Page (‘/sign_in’).   
onClickSignInButton(username:string, password:string) : call backend ‘/signin’ API.     
onClickSignUpButton(): redirect to sign up page.   

3. Main Page(‘/main’).   
onClickRoomButton() : pop-up brief room title and “SHOW DETAIL” button.   
onClickMeetingButton() :  pop-up brief meeting information, and show detail button which redirects to Meeting Detail Page.    
onClickRefreshButton() : refresh the main page.   
onClickCreateMeetingButton() : redirect to Meeting Create Page.   

4. Meeting List Page(‘/meeting’).   
onClickFilterButton(location : string, time : datetime, tags : string[]) :    
onClickMeetingTitleButton() : redirect to Meeting Detail Page.   
onClickBackButton() : redirect to Main Page.   

5. Meeting Detail Page(‘/meeting/:id’).   
onClickEditButton() : redirect to Meeting Edit page.   
onClickDeleteButton() : pop-up the check window and if clicked yes, call ‘/api/meeting/:id’ delete.   
onClickUser() : show the user information    
onClickConfirmButton() : call ‘/api/comment’ post.   
onClickToggleButton(joinOrQuit: int) : call ‘/api/meeting/:id/toggle’ put.    
onClickBackButton() : redirect to Meeting List page.   

6. Meeting Create Page(‘/meeting/create’).   
onClickTagsButton() : show the list of tags.   
onClickAccessScopeButton() : pop-up a list of clubs.   
onClickLocationButton() : pop-up a map.   
onClickTimeButton() : pop-up a calendar.   
onClickConfirmButton() : create meeting and redirect to Meeting Detail Page.   
onClickBackButton() : redirect to Main Page.   

7. Meeting Edit Page(‘/meeting/:id/edit’).   
onClickTagsButton() : show the list of tags.   
onClickAccessScopeButton() : pop-up a list of clubs.   
onClickLocationButton() : pop-up a map.   
onClickTimeButton() : pop-up a calendar.   
onClickConfirmButton() : modify meeting and redirect to Meeting Detail Page.   
onClickBackButton() : redirect to Meeting Detail Page.   


8. My Meeting List(‘/meeting/mylist’).     
onClickCancelButton() : cancel the selected meeting.   
onClickBackButton() : redirect to Main Page.   

9. Club List Page(‘/club’).   
onClickClubEditButton(): redirect to Club Edit page.   
onClickClubDetailButton(): redirect to Club Detail page.   
onClickSearchButton(): redirect to Club Search Page.   
onClickCreateButton(): redirect to Club Create Page.   
onClickBackButton() : redirect to Main Page.   

10. Club Detail Page(‘/club/:id’).   
onClickMemberNameButton(userId: integer) : pop-up the selected user’s profile.   
onClickJoinButton() : make a pending request by calling club API.   
onClickQuitButton() : pop-up confirm message, quit the club and redirect to Club List Page.   
onClickBackButton() : redirect to Club List Page.   

11. Club Create Page(‘/club/create’).   
onClickConfirmButton() :create club and redirect to Club List Page.    
onClickBackButton() : pop-up confirm message, and redirect to Club List Page.   

12. Club Edit Page(‘/club/:id/edit’).    
onClickKickButton(userId:integer) : kick the user by calling club API.    
onClickMemberNameButton(userId:integer) : show brief description of the user.    
onClickPendingButton() : redirect to Club Pending Page.   
onClickDeleteButton() : delete club by calling club API.   
onClickConfirmButton() : confirm edit by calling club API.   
onClickBackButton() : redirect to Club List Page.   

13. Club Search page(‘/club/search’).   
onClickBackButton() : redirect to Club List Page.          
onClickClubNameButton() : redirect to Club Detail Page.   
onClickSearchButton(input:string) : search clubs by the input.    

14. Club Pending Page(‘/club/:id/pending’).   
onClickAcceptButton() : accept pending request by calling club API.   
onClickRefuseButton() : refuse pending request by calling club API.   
onClickBackButton() : redirect to Club Edit Page.   
onClickUserName(user_id:integer) : show brief info of the user.   

15. My Profile Page(‘/mypage’).   
onClickEditButton() : redirect to My Profile Edit Page.   
 
16. My Profile Edit Page(‘/mypage/edit’).   
onClickFindPhotoButton() : make a pop-up to find a photo and upload it by calling photo API.   
onClickDeletePhotoButton() : delete photo by calling photo API.    
onClickConfirmButton() : confirm change on my profile by calling user API.    
onClickBackButton() : redirect to My Profile Page.   

17. My Room Page(‘/mypage/room’).   
onClickRegisterButton() : redirect to My Room Register Page.   
onClickPendingButton() : redirect to My Room Pending Page.   
onCickEditButton() : redirect to My Room Edit Page.   
onClickDeleteButton() : delete my room by calling room API.    

18. My Room Register Page(‘/mypage/room/register’).   
onClickAccessScopeButton() : make a pop-up for set access scope.    
onClickAddressButton() : make a pop-up for finding the address.    
onClickConfirmButton() : register my room by calling room API.    
onClickBackButton() : redirect to My Room Page.   

19. My Room Edit Page(‘/mypage/room/edit’).   
onClickAccessScopeButton() : make a pop-up for set access scope.    
onClickAddressButton() : make a pop-up for finding the address.    
onClickConfirmButton() : confirm change on my room info by calling room API.    
onClickBackButton() : redirect to My Room Page.   

20. My Room Pending Page(‘/mypage/room/pending’).   
onClickAcceptButton() : accept a request by calling room API.   
onClickRefuseButton() : refuse a request by calling room API.   
onClickBackButton() : redirect to My Room Page.   

21. Room Detail Page(‘room/:room_id’).   
onClickHostNameButton(user_id:integer) : show brief user info.   
onClickBackButton() : redirect to Main Page.   

### Subcomponents

1. Header.  
onClickLogOutButton() : logout by calling user API.   
onClickLogoButton() : redirect to Main Page.   
onClickMyPageButton() : redirect to My Profile Page.   

2. MainSidebar.   
onClickMeetingListButton() : redirect to Meeting List Page.   
onClickMyMeetingButton() : redirect to My Meeting Page.   
onClickMyClubListButton() : redirect to My Club List Page.   

3. ProfileSidebar.   
onClickProfileButton() : redirect My Profile Page.   
onClickMyRoomButton() : redirect to My Room Page.   

4. Comment.   
onClickConfirmButton() : upload a comment by calling comment API.   
onClickDeleteButton() : delete the comment by calling comment API.   
onClickEditButton() : make pop-up to modify the comment by calling comment API.   
  
5. Calendar.    
onClickReserveButton() : make pop-up to make a reservation and make reservation by calling room API.   
onClickDateToggleButton() : toggle whether the date is available or not and update it by room API.   
onClickPrevButton() : make  month decrement by 1.   
onClickNextButton() : make month increment by 1.   

### Services

1. user_service.   
sign_up(email:string, nickname:string, password:string) -> Promise<{status:boolean, reason:enum}> : call Backend signup API, and create a new user.    
sign_in(email:string, password:string) -> Promise<boolean> : call Backend signin API, and return the result.    
sign_out(user_id : integer) -> Promise<boolean> : call signout API.    
get_user_info(user_id : integer) -> Promise<user> : call Backend user API, and return the user.    

2. meeting_service.   
get_meeting_list() -> Promise<meetings[]> : call Backend meeting API, and return the meeting list.     
create_meeting(title:string, content:string, max_number:integer, access_scope:club[], time:date, location:string) -> Promise<meeting> : call backend API and create new meeting.    
edit_meeting(title:string, content:string, max_number:integer, access_scope:club[], time:date, location:string, meeting_id:integer) -> Promise<meeting> : call backend API and edit new meeting by id.    
delete_meeting(meeting_id:integer) -> Promise<boolean> : call backend API and delete a meeting.    
get_meeting_list_by_author(author_id:integer) -> Promise<meetings[]> : call Backend meeting API, and return the meeting list the author made.    

3. club_service.   
get_club_list() -> Promise<clubs[]> : call Backend club API and return the whole list.    
create_club(title:string, description:string) -> Promise<club> : call Backend club API and create a new Club.    
edit_club(title:string, description:string, club_id:integer) -> Promise<club> : call Backend club API and edit a club by id.    
delete_club(club_id:integer) -> Promise<boolean> : call Backend API and delete a club by id.    
get_club_list_by_id(leader_id:integer) -> Promise<club[]> : call Backend API and return the club list the leader made.    

4. comment_service.   
get_comment_list(article_id:integer) -> Promise<comment[]> : call Backend comment API and return comments of the given article.   
create_comment(content:string, article_id:integer, IsRoom:boolean) -> Promise<comment> : call Backend comment API and create a new comment.   
edit_comment(content:string, comment_id:integer) -> call Backend comment API and edit a comment by id.    
delete_comment(comment_id:integer) -> Promise<boolean> : call Backend API and delete a comment by id.    

5. photo_service.   
upload_photo(photo) -> Promise<boolean> : call Backend photo API and upload a photo.    
get_photo_by_id(photo_id:integer) -> Promise<photo> : call Backend photo API and get a photo by id.    
edit_photo(photo_id:integer, newPhoto) -> Promise<boolean> : call Backend API and upload a photo.    
delete_photo(photo_id:integer) -> Promise<boolean> : call Backend API and delete a photo by id.    

6. room_service.   
create_room(title:string,description:string,capacity:integer,access_scope:clubs[],address:string ,calendar) -> Promise<room> : call Backend room API and create room.     
get_room_by_id(host_id:integer) -> Promise<room> : call Backend room API and get a room by id.    
edit_room(title:string,description:string,capacity:integer,access_scope:clubs[],address:string,calendar, host_id:integer) -> Promise<room> : call Backend room API and edit a room.    
delete_room(host_id:integer) -> Promise<boolean> : call Backend room API and delete a room by host id.    




## Backend Design
### REST API
Based on the MVC architecture above, we designed our RESTful API as shown below.
|**model**        |**api**|**get**|**post**|**put**|**delete**|
|-----------------|---|---|---|---|---|
|**user**         |`/user/sign_up/`||create new user|||
|                 |`/user/sign_in/`||login|||
|                 |`/user/sign_out/`|log out||||
|                 |`/user/check_signin/`|check whether the user is logged in||||
|                 |`/user/:id/`|get a specific user info||update user's profile||
|                 |`/user/:id/profile/`|get a specific user's profile image||update user's profile image||
|**Meeting**      |`/meeting/`|get a whole meetings|create a new meeting|||
|                 |`/meeting/:id/`|get a specific meeting||edit the meeting|delete the meeting|
|                 |`/meeting/:id/toggle/`|||join or quit the meeting||
|                 |`/meeting/joined/`|get a list of meetings where the user joined||||
|**Club**         |`/club/`|get a whole clubs list|create a new club|||
|                 |`/club/:id/`|||edit the club info|delete the club|
|                 |`/club/:id/toggle/`|||join or quit the club||
|**Room**         |`/room/`||create a new room|||
|                 |`/room/:id/`|get a specific room info||||
|                 |`/room/host/`|get a specific room info by host_id||edit the room info|delete the room|
|**Comment**      |`/comment/`||create a new comment|||
|                 |`/comment/:id/`|||edit the comment|delete the comment|
|                 |`/comment/room/:room_id/`|get a room comments list by room_id||||
|                 |`/comment/meeting/:meeting_id/`|get a meeting comments list by meeting_id||||
|**RequestToClub**|`/request_to_club/`||create a new user-club pair|||
|                 |`/request_to_club/user/:user_id/`|get a user-club pairs list by user_id|||delete the user-club pair|
|                 |`/request_to_club/club/:club_id/`|get a user-club pairs list by club_id||accept or decline the user-club pair||
|**RequestToRoom**|`/request_to_room/`||create a new user-room pair|||
|                 |`/request_to_room/user/:user_id/`|get a user-room pairs list by user_id|||delete the user-room pair|
|                 |`/request_to_room/room/:room_id/`|get a user-room pairs list of my room||accept or decline the user-room pair||

### JSON format of request
POST and PUT requests should contain data using the JSON format in the body of the request.

- User : `{email: string, name: string, password: string}`
- Meeting : `{title: string, content: string, maxMembers: int}`
TODO: Access scope, Tag, Location, Time, Photo
- Club : `{title: string, content: string}`
- Room : `{title: string, content: string, capacity: int}`
TODO: Access scope, Calendar object, Location, Photo
- Comment : `{content: string, section: string, articleId: int}`
- RequestToClub : `{clubId: int}`
- RequestToRoom : `{roomId: int}`

And the user information will be included in the `request` automatically. You can access it by `request.user`

### HTTP status code of response
For each API you should respond with the appropriate HTTP response code.
The list of response codes you should use is as follows:

- `200` (Ok) : Request was responded successfully.
- `201` (Created) : Request has created new resources successfully.
- `204` (No Content) : Request was responded successfully but without any content.
- `400` (Bad Request) : Failed to decode request body or failed to retrieve necessary key-value from json (`KeyError`).
- `401` (Unauthorized) : Request requires authentication. This should be returned if you are requesting without signing in.
- `403` (Forbidden) : Request is forbidden. This should be returned if your request tries to modify resources of which you are not the owner.
- `404` (Not Found) : Requested resource is not found. 
- `405` (Method not allowed) : Requested URL does not allow the method of the request.

### JSON format of response
**user**
- POST `/user/sign_up/`: Response with a JSON having user's id. 
- POST `/user/sign_in/`: Response with a JSON having user's id.
- GET `/user/sign_out/`: HTTPResponse 204.
- GET `/user/check_signin/`: HTTPResponse 200.
- GET `/user/:id/`: Response with a JSON dictionary having user's name, email, intro.
- PUT `/user/:id/`: HTTPResponse 200
- GET `/user/:id/profile/`: Response with a profile image. 
- POST `/user/:id/profile/`: HTTPResponse 200
- DELETE `/user/:id/profile/`: HTTPResponse 200

**meeting**
- GET `/meeting/`: Response with a JSON having a list of dictionaries for each meeting's `id`, `title`, `content`, `author`, `maxMembers`, and `currentMembers`. The value of the `author` is a dictionary which contains author's `id`, `name`, `email`, and `self_intro`. The value of the `currentMembers` is a list of dictionaries which contains each member's information, same with author's dictionary.
- POST `/meeting/`: Response with a meeting's id as JSON format.
- GET `/meeting/:id/`: Response with a JSON having a dictionary for the target meeting's `id`, `title`, `content`, `author`, `maxMembers`, and `currentMembers`. The value of the `author` is a dictionary which contains author's `id`, `name`, `email`, and `self_intro`. The value of the `currentMembers` is a list of dictionaries which contains each member's information, same with author's dictionary.
- PUT `/meeting/:id/`: Update the target meeting. Response with a meeting's id as JSON format.
- DELETE `/meeting/:id/`: HttpResponse
- PUT `/meeting/:id/toggle/`: HttpResponse
- GET `/meeting/joined/`: Response with a JSON having a list of dictionaries for each joined meeting's `id`, `title`, `content`, `author`, `maxMembers`, and `currentMembers`. The value of the `author` is a dictionary which contains author's `id`, `name`, `email`, and `self_intro`. The value of the `currentMembers` is a list of dictionaries which contains each member's information, same with author's dictionary.

**club**
- GET `/club/`: Response with a JSON having a list of dictionaries for each meeting's `id`, `title`, `content`, `author`, and `members`. The value of the `author` is a dictionary which contains author's `id`, `name`, `email`, and `self_intro`. The value of the `members` is a list of dictionaries which contains each member's information, same with author's dictionary.
- POST `/club/`: HttpResponse
- PUT `/club/:id/`: HttpResponse
- DELETE `/club/:id/`: HttpResponse
- PUT `/club/:id/toggle/`: HttpResponse

**room**
- POST `/room/`: HttpResponse
- GET `/room/:id/`: Response with a JSON having a dictionary for the target room's 'id', 'title', 'description', 'capacity', 'address', 'host_id', 'dates'. The value of 'dates' is a list of the text.
- GET `/room/host/`: Response with a JSON having a dictionary for the target room's 'id', 'title', 'description', 'capacity', 'address', 'host_id', 'dates'. The value of 'dates' is a list of the text.
- PUT `/room/host/`: HttpResponse
- DELETE `/room/host/`: HttpResponse

**comment**
- POST `/comment/`: HttpResponse
- PUT `/comment/:id/`: HttpResponse
- DELETE `/comment/:id/`: HttpResponse
- GET `/comment/room/:room_id/`: Response with a JSON having a list of dictionaries for each filtered comment's `id`, `content`, `articleId`, and `author`. The value of the `author` is a dictionary which contains author's `id`, `name`, `email`, and `self_intro`.
- GET `/comment/meeting/:meeting_id/`: Response with a JSON having a list of dictionaries for each filtered comment's `id`, `content`, `articleId`, and `author`. The value of the `author` is a dictionary which contains author's `id`, `name`, `email`, and `self_intro`.

**request to club**
- POST `/request_to_club/`:
- GET `/request_to_club/user/:user_id/`
- DELETE `/request_to_club/user/:user_id/`
- GET `/request_to_club/club/:club_id/`
- PUT `/request_to_club/club/:club_id/`

**request to room**
- POST `/request_to_room/`:
- GET `/request_to_room/user/:user_id/`
- DELETE `/request_to_room/user/:user_id/`
- GET `/request_to_room/room/:room_id/`
- PUT `/request_to_room/room/:room_id/`

# Implementation Plan
 We divided our project into 6 sections ; sign in/up, meetings, clubs, profile and rooms, and map APIs. Definitely sign in/up has the highest priority, followed by meetings, which is our core feature. Since we need Kakao map APIs to make our meetings features, it also has high priority. But to get a developer API key, we need our domain. We will try to get it ASAP.    
 Clubs feature comes after meetings. Since profile and rooms are related, we will develop both at the same time. So we will try to complete sign in/up and core features of meetings without map APIs in Sprint 2. And we will develop our clubs features in Sprint 3. Rooms and profile will be developed in Sprint 4,5. Map APIs will be integrated ASAP.   

![ImplementationPlan1104](https://user-images.githubusercontent.com/30401396/140332020-ca16692e-e016-45d8-b98c-84d7e5968725.jpg)


 We estimated the difficulties and time consumption of each section from 1 to 5.
|Section|Feature|Difficulty|Time|Sprint|Person|Challenge|
|---|---|---|---|---|---|---|
|Sign Up|Sign up and go to Main Page|1|1h|2|강휘현||
|Sign In|Sign in and go to Main Page|1|1h|2|강휘현||
|Meetings|Main Page without map|2|3h|2|강휘현||
|Meetings|Create and edit a meeting|2|3h|2|김준오||
|Meetings|Showing list and filtering the list|3|6h|2|차승빈||
|Meetings|Join and cancel a meeting. Show the list of meetings which I applied for.|4|8h|2|이의진, 김준오|dealing with special case like deleting a meeting while joining in backend|
|Profile&Rooms|Show and edit my profile|5|6h|3,4|강휘현|Photo|
|Profile&Rooms|Show, register, and edit my room|5|10h+|3.4|김준오|Calendar. Map for pinpoint|
|Profile&Rooms|Accept or reject My room’s requests|5|6h|3,4|이의진, 차승빈||
|Clubs|Create and manage a club|3|10h|4,5|차승빈|dealing with pending requests in backend|
|Clubs|Showing list of the clubs which current user joined.|3|4h|4,5|강휘현||
|Clubs|Join or quit a club|4|8h|4,5|이의진|dealing with special case like deleting a club while joining in backend|
|Clubs|Search a club by keyword|3|8h|4,5|김준오||
|Map APIs|Show nearby meetings and rooms in Main page|5|1d|ASAP|김준오, 차승빈|Showing and modifying map|
|Map APIs|Show map in which a user can pinpoint a place|5|1d|ASAP|이의진, 강휘현|Showing and modifying map|



# Testing Plan

## Unit Testing

 We will test every module and component. we will use the following frameworks to test modules and component:    
React: jest & enzyme.   
Django: python unit test.   
We expect the code coverage is over 90%.    

## Functional Testing.   
 Every APIs should be tested, we will use the following frameworks and mock data to test.    
React: jest & enzyme.   
Django: python unit test.   

## Acceptance & Integration Testing
 For the acceptance test, we will use Cucumber. We already made expected user stories about our service. With them. All acceptance will be tested in Sprint 5.    
 For the integration test, we will use Travis CI.







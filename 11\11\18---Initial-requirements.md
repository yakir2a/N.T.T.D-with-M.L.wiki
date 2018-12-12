## _**1. server side**_
* User registration:
    * Facebook.
    * Google.
    * Through website/game.
* Database server requirement
   * in following meeting look into what usage to expect.
## _**2. API server**_
briefly explained the purpose of API server as a "middle man" between the database server and client side

## _**3. visual look of admin/private user elements**_
### **Admin**
* Pages:
   * User management:
      * edit user personal information.
      * view user data and statistic's.
      * remove\freeze user.
      * enable to add data field for users in the future.
   * Periodical Report that includes:
      * number of new users/quit users.
      * cross compering of users who quit by there disability.
      * cross compering users who quit and there total play time divide in time category(under 3 hours, 3-9 hours, etc).
      * number of new user by type and level of game.
      * the amount of quit users according to their progress during the course of their activity.
      * number of new and total inactive users.
      *	median number of game hours of all users.
      * cross compering users age and playtime.
   * Statistic:
      * exported to csv format.
      * follow-up statistics on the user's progress in the game.
      * general statistics by type of diagnosis of all users.
   * future option: organisation subscription:
      * organisation member - ability to produce statistic and follow on organisation level.
      * able to view user list through organisation account.
### **Private user**
* Pages:
    * Private data - fields.
    * Reports and statistics.
    * Payment.
## _**4. Database structure**_
* Users
    * Types: admin, private (potential: organizational, member)
    * User fields: 
        * Admin: First name, last name, cell phone, address, email, password, date of birth.
        * Private user: First name, last name, cell phone, address, email, occupation, date of birth, password, diagnosis (- get from Marcos the list of Learning Disabilities).
    * Access authorization:
        * Admin: can change user private information (except payment details).
        * Private user: can change payment details (change other details only by admin).
## _**5. Initial planning for the payment system for a private user**_
* Free trial on a time basis - sending mail at the end and blocking in case of non-payment (active or frozen user).
* subscription options: Monthly, quarterly, semi-annual and yearly 
(Prices respectively - to receive from Marco)
# REST-Services
### MemberService
**rest/groups/groupId/members**
* GET   
  * Gets all members in a given group.
* POST
  * /{email}/ - Invites a user to a given group.
* PUT
  * /{email}/{status} - Changes a user status within a group.
* DELETE
  * /{email} - Deletes a member from the group
### DispursementService
**rest/groups/{groupId}/disbursement/**
* GET 
  * /{user_email}/user - Gets the dispursments from a user in a group
* POST
  * Adds a dispursement to a user in a given group.
* PUT
  * /{userEmail}/{response} - Changes the status of a dispursement
### GroupService
**rest/groups/**
* GET
  * Gets all the groups in database
  * /{groupId} - Gets an given group
  * /{email}/invites - gets all the invites to a user
  * /list/{email} - Gets all the groups a user is a member of.
  * /balance/{groupId} - Gets the group balance.
  * /payment/{groupId}/{email} - Gets payment by a member
* POST
  * Adds a group to the database.
  * /newPayment/ - Adds a new payment two group.
* PUT
  * /{groupId} - Updates a group
  * /updatePayment/{payId} - Updates a payment
  * /updateBalances/{groupId}/{email1}/{email2}/{amount} - Updates a payment between two members.
* DELETE
  * /{groupId} - Deletes a group
### NotificationService
**rest//notifications/{userEmail}"**
 * GET
   * Gets all the notifications to a user.
 * PUT
   * Sets a notification to seen
   * /seenAll/ - Updates all notifications to seen.
### SessionService
**rest/session/**
 * GET
   * Gets a session
 * POST
   * Creates a session
 * DELETE
   * Deletes a session
### ShoppingListService
**/groups/{groupId}/shoppingLists/**
 * GET
   * Gets all the shoppinglists connected to a group.
   * Gets all the shoppinglists connected to a user and group.
   * /{shoppingListId}/ - Gets a shoppinglist with id.
   * /{shoppingListId}/items - Gets the items in a shoppinglist.
   * /{shoppingListId}/items/{itemId} - Gets an item in the shoppinglist.
   * /{shoppingListId}/users - Gets all the user connected to a shoppinglist.
 * POST
   * /addShoppingList/ - Adds a shoppinglist.
   * /{shoppingListId}/items - adds a item to shoppinglist.
   * /{shoppingListId}/users - Adds  users to a shoppinglist.
   * /{shoppingListId}/users/{userId} - adds a user to a shoppinglist.
 * PUT
   * Updates a shoppinglist.
   * /items/{status} - Updates the status of a item.
 * DELETE
   * /{shoppingListId} - Deletes a shoppinglist.
   * /{item} - deletes an item in a shoppinglist.
   * /{shoppingListId}/users/{userId} - Removes a user from a shoppinglist.
### StatisticsService
**/groups/{groupId}/statistics/**
 * GET
   * Gets statistics chores per user
   * /costs/ - Gets dispursements cost per user.
   * /choreStatus/ - Gets chore status.
   * /userDebt - Gets the user debt.
### TaskService
**/groups/{groupId}/task/**
 * GET
   * Gets all chores.
   * /{choreId}/ - gets an chore
   * /CompletedBy/{choreId} - Gets who the chore is completed by.
 * POST
   * Adds a chore.
 * PUT
   * /CompletedBy/{choreId} - Updates a chore with completed by.
   * /{choreId} - Updates a chore.
 * DELETE
   * /{choreId} - Deletes a chore.
### UserService
**rest/user**
 * GET
   * /{email} - gets an user
   * /emailCheck/{email} - Check if a email is valid.
 * POST
   * Adds a user
 * PUT
   * /{user} - updates a user.
   * /forgotPw/{toEmail} - Resets a password
 * DELETE
   * /{email} - Deletes a user
### WallpostService
**rest/wallposts**
 * GET
   * /{groupId} - gets all the wallposts to a group.
   * /{groupId}/{email} - gets all wallposts from a user
 * POST
   * Posts a wallpost.
 * DELETE
   * Deletes a wallpost.
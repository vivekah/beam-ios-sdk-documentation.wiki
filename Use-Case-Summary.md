In this guide, we go over common use cases that relate to our Beam iOS SDK.

## Choice
This section describes the use cases for nonprofit choice related SDK widgets and functions.

### Nonprofit Widget Full 
* Where: Before or After Order Checkout
* What: Customer can "favorite" (or select) 1 of max 4 nonprofits from the dialog that is shown.
* How: [Choice Widget (with Transactions)](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Nonprofit-Widget)

### Choice Widget Compact 
* Where: Before or After Order Checkout
* What: Customer can tap this to open the Full Screen Choice Widget. If a user already has a favorited nonprofit, it will describe the impact for the individual transaction (i.e. funding the protection of 31 trees in local forests) 
* How: [Choice Widget Compact](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Nonprofit-Widget#choice-widget-compact)

## Impact
This section describes the use cases for Impact related SDK widgets, widget tabs, and functions. 

### Impact Widget - **My Impact tab**
* Where: Profile or Order Confirmation
* What: Customer tracks their progress towards a personal goal (e.g., funding the protection of 30 trees in local forests)
* How: [Impact Widget](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Impact-Widget)

### Impact Widget - **Community Impact tab**
* Where: Profile or Order Confirmation
* What: Customer tracks the community's progress towards a collective goal (e.g., funding the protection of 100,000 tress in local forests)
* How: [Impact Widget](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Impact-Widget)

### Impact Summary 
* Where: Order Confirmation or Rewards
* What: Customer sees a dialog that shows both the progress tracking a personal goal. This is tappable to open the full impact widget.
* How: [Launch Impact Dialog Function](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Impact-Widget#impact-summary)

## Transaction
This section describes the use cases relating to our Transaction function.

### Create Transaction
* Where: Order Creation
* What: In the case of a Customer creating a new order
* How: [Create Transaction Function](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Transaction-Handling)

### Cancel Transaction
* Where: Order History, Profile
* What: In the case of a Customer needing an order to be canceled or refunded, you can remove the transaction that was made
* How: [Cancel Transaction Function](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Transaction-Handling)

## User Account
This section describes the use cases relating to User Accounts.

### Register User Account
* Where: User login, registration, or anytime you need the User's Beam UserID
* What: The User's Beam UserID is required for most of the SDK widgets and functions
* How: [Register User Function](https://github.com/vivekah/beam-ios-sdk-documentation/wiki#user-deletion)

### Delete User Account (Soft Delete)
* Where: User Account Deletion (Soft Delete)
* What: The User would like to delete their account but not permanently 
* How: [Delete User Function](https://github.com/vivekah/beam-ios-sdk-documentation/wiki#user-deletion)

### Delete User Account (Hard Delete)
* Where: User Account Deletion (Hard Delete)
* What: The User would like to delete their account permanently including any data
* How: [Delete User Function](https://github.com/vivekah/beam-ios-sdk-documentation/wiki#user-deletion)
# No-user in the API access
There's no requirement for user registration accessing with the API.
We applied some changes in the application_controller in order to accomplish that.

//# For APIs, you may want to use :null_session instead.

protect_from_forgery with: :null_session

As the API can't be accessed through a user, the upvote functionality has changed and now no user is required in order to upvote.
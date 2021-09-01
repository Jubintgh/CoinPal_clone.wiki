## Session Routes
> * GET /api/auth - returns a user object if user is authenticated
> * POST /api/auth/login - logs the user in, returns a user object if credentials are correct
> * POST /api/auth/logout - logs the user out, returns an object containing logout message
> * POST /api/auth/signup - creates new user, logs them in, returns a user object if submitted information validate
> * GET /api/auth/unauthorized - Returns unauthorized JSON when flask-login authentication fails


## User Routes
> * GET /api/users - returns a list of user objects
> * GET /api/users/:userid - returns a single user object based on user id gotten from the pram
> * PUT /api/users/:userid - updates a single users information returns updated user object

## Wallet Routes
> * GET /api/wallet/:userid - returns user's balance
> * PUT /api/wallet/:userid - updates user's balance

## Transaction Routes
> * GET /api/transactions/:userid - returns a list of transaction objects of the logged in user
> * GET /api/transactions/requests - returns a list of "pending" transaction objects for the logged in user
> * PUT /api/transactions/<int:id>/<transaction_t> - updates transaction status to rejected or paid, returns the updated transaction object when funds request is rejected
> * POST /api/transactions/<int:id>/type/<filter_t> - creates a new transaction record that is either of type pay or request, returns the new transaction object
> * DELETE /api/transactions/<int:id>/delete - Deletes the fund request, returns status 200


## Friends
> * GET /api/friends - returns a list of friend objects of the logged in user
> * POST /api/friends - creates a new friend relationship, returns status 200
> * PUT /api/friends/requests - updates an existing friend request status - (reject/accept) request
> * DELETE /api/friends - deletes an existing friendship record

## Markets
> * GET api/markets/search - returns a list of crypto currencies matching the partial string
> * GET api/markets/coins - returns a list of crypto currencies
> * GET api/markets/info - returns a list of crypto currency markets
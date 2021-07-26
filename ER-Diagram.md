![Entity Relationship Diagram - CoinPal](https://github.com/Jubintgh/Venmo_clone/blob/main/about/Untitled%20Diagram.svg)

## Users
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|user_name| varchar(255)| not null, unique |
|first_name| varchar(50)|not null|
|last_name| varchar(50)|not null |
|email| varchar(50)|not null, unique|
|hashed password| varchar(50)|not null|
|user_balance| datetime| not null|
|wallet_id| integer(255)| not null|
|created_at| datetime| not null|

<br>
<br>

## Payment_request 
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|from_user_id | INTEGER(255)| not null|
|to_user_id | INTEGER(255)| not null|
|amount| DECIMAL| not null|
|crypto_type | INTEGER| not null|
|created_at | datetime| not null|
* from_user_id references users table
* to_user_id references users table

<br>
<br>

## Transactions
| Column name | Data type| Details |
|---|---|---|
|transaction_id| integer| not null, primary key|
|from_user_id| integer| not null|
|to_user_id| integer| not null|
|amount| decimal| not null|
|crypto_type | varchar| not null|
|created_at | datetime| not null|
* from_user_id references users table
* to_user_id references users table

<br>
<br>

## Crypto_Wallet
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|user_id | integer| not null|
|Ethereum_balance| decimal| not null|
|Bitcoin balance| decimal| not null|
|Tether balance| decimal| not null|
|created_at | datetime| not null|
* user_id references users table

<br>
<br>

## Friend_Request
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|from_user_id| integer| not null|
|to_user_id| integer| not null|
|created_at | datetime| not null|
* from_user_id references users table
* to_user_id references users table

## messages
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|user_id| integer| not null|
|message_body| varchar(255)| not null|
|read_status| boolean| not null|
|created_at | datetime| not null|
* user_id references users table
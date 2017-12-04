Welcome to the greed wiki!
I'm still thinking about the structure of the program.

### Products
Products should have 4 attributes: **name**, **description**, **image** and **price**.
![Telegram displays the attributes like this.](https://i.imgur.com/8yHmFjx.png)

### Possible payment methods
* Manual (add credit to your greed account using cash)
* Credit Card (using [Stripe](https://stripe.com/) and [Telegram Payments](https://core.telegram.org/bots/payments))
* Bitcoin, Litecoin and Ethereum (using [Coinbase](https://www.coinbase.com/))
* [Paypal](https://www.paypal.com)

# Database
## Table "users"
- id biginteger PRIMARY KEY
- credit decimal(2) DEFAULT 0

## Table "admins"
- user biginteger FOREIGN KEY (users)
- _misc permissions_

## Table "products"
- name varchar PRIMARY KEY
- description text
- price decimal(2) NOT NULL
- image varchar
- stock integer

## Table "transactions"
- 

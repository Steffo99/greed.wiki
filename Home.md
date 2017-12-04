Welcome to the greed wiki!
I'm still thinking about the structure of the program.

### Legal notes
[https://stripe.com/it/prohibited-businesses](https://stripe.com/it/prohibited-businesses)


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
- first_name varchar NOT NULL
- last_name varchar
- username varchar UNIQUE?

_maybe use the list of transactions to calculate the current amount of credit?_

## Table "admins"
- user biginteger REFERENCES users (id)
- _misc permissions_

## Table "products"
- name varchar PRIMARY KEY
- description text
- price decimal(2) NOT NULL
- image varchar
- stock integer

## Table "transactions"
- transaction_id varchar PRIMARY KEY
- provider varchar NOT NULL
- provider_data text
- info order_info
- user REFERENCES users (id) NOT NULL
- amount decimal(2) NOT NULL
- notes text

### Domain "order_info"
- name varchar
- email varchar
- address varchar
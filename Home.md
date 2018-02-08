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
todo

# Menu structure
* [X] Admin menu
  * [X] Products
    * [X] Add product
    * [X] Edit product
    * [ ] Delete product
  * [ ] Orders
  * [ ] Users
    * [ ] Add funds
    * [ ] Manual debt
  * [X] User menu
    * [ ] Order
      * [ ] Cart menu
    * [ ] Order status
    * [X] Add funds
      * [X] Cash
      * [X] Credit card
    * [ ] Transactions
```
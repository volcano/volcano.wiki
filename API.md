An API key can be easily created via Control Panel -> Settings -> API Keys. You may save the key to `fuel/app/config/development/db.php` for easy local testing. An api_key parameter must be provided for production requests.

The examples below ([using HTTPie](https://github.com/jkbr/httpie)) are just that - _examples_. Take a look at the [API controllers](https://github.com/volcano/billing/tree/master/fuel/modules/api/classes/controller) and [validation classes](https://github.com/volcano/billing/tree/master/fuel/app/classes/validation) for the full list of supported parameters. The API will respond appropriately if any required parameters are missing.

Don't forget to include your domain for the request URIs below!

Sellers
-------

__Get__

    $ http /api/sellers/:id

__Create__

    $ http -f POST /api/sellers name="Company ABC" contact[company_name]="Company ABC, Inc" contact[email]="support@companyabc.com"

__Update__

    $ http -f PUT /api/sellers/:id name="Company XYZ"


### Contacts

__List__

    $ http /api/sellers/:sellerId/contacts

__Get__

    $ http /api/sellers/:sellerId/contacts/:id

__Create__

    $ http -f POST /api/sellers/:sellerId/contacts company_name="Company ABC, Inc" email="support@companyabc.com"

__Update__

    $ http -f PUT /api/sellers/:sellerId/contacts/:id company_name="ABC, Inc"

__Delete__

    $ http DELETE /api/sellers/:sellerId/contacts/:id


### Gateways

__List__

    $ http /api/sellers/:sellerId/gateways

__Get__

    $ http /api/sellers/:sellerId/gateways/:id

__Create__

    $ http -f POST /api/sellers/:sellerId/gateways type="credit_card" processor="authorizenet" meta[api_key]=OP62jMu7XH6iEQVOgz meta[api_secret]=DK6dfs3226iEQV227f meta[sandbox]=1

__Update__

    $ http -f PUT /api/sellers/:sellerId/gateways/:id meta[sandbox]=0

__Delete__

    $ http DELETE /api/sellers/:sellerId/gateways/:id


### Callbacks
Checkout the [[Callbacks]] wiki page for more information.

__List__

    $ http /api/sellers/:sellerId/callbacks

__Get__

    $ http /api/sellers/:sellerId/callbacks/:id

__Create__

    $ http -f POST /api/sellers/:sellerId/callbacks event="customer.order.create" url="http://companyabc.com/api/order"

__Update__

    $ http -f PUT /api/sellers/:sellerId/callbacks/:id url="http://api.companyabc.com/order"


__Delete__

    $ http DELETE /api/sellers/:sellerId/callbacks/:id


Products
--------
Checkout the [[Products, Options and Fees]] wiki page for more information.

__List__

    $ http /api/products

__Get__

    $ http /api/products/:id

__Create__

    $ http -f POST /api/products name="Web Hosting"

__Update__

    $ http -f PUT /api/products/:id name="Hosting"

__Delete__

    $ http DELETE /api/products/:id


### Metas

__List__

    $ http /api/products/:productId/metas

__Get__

    $ http /api/products/:productId/metas/:id

__Create__

    $ http -f POST /api/products/:productId/metas name="Capacity"

__Update__

    $ http -f PUT /api/products/:productId/metas/:id name="Size"


### Meta Options

__List__

    $ http /api/products/:productId/metas/:metaId/options

__Get__

    $ http /api/products/:productId/metas/:metaId/options/:id

__Create__

    $ http -f POST /api/products/:productId/metas/:metaId/options value="128GB"

__Update__

    $ http -f PUT /api/products/:productId/metas/:metaId/options/:id value="1TB"


### Options

__List__

    $ http /api/products/:productId/options

__Get__

    $ http /api/products/:productId/options/:id

__Create__

    $ http -f POST /api/products/:productId/options name="Virtual Private Server"

__Update__

    $ http -f PUT /api/products/:productId/options/:id name="VPS"

__Delete__

    $ http DELETE /api/products/:productId/options/:id


### Fees

__List__

    $ http /api/products/:productId/options/:optionId/fees

__Get__

    $ http /api/products/:productId/options/:optionId/fees/:id

__Create__

    $ http -f POST /api/products/:productId/options/:optionId/fees name="Subscription" interval="1" interval_unit="month" interval_price="9.99"

__Update__

    $ http -f PUT /api/products/:productId/options/:optionId/fees/:id interval_price="7.99"

__Delete__

    $ http DELETE /api/products/:productId/options/:optionId/fees/:id


Customers
---------

__List__

    $ http /api/customers

__Get__

    $ http /api/customers/:id

__Create__

    $ http -f POST /api/customers contact[first_name]="Scatman" contact[last_name]="John" contact[email]="imthescatman@scatman.com"

__Update__

    $ http -f PUT /api/customers/:id balance="-10.00"

__Delete__

    $ http DELETE /api/customers/:id


### Contacts

__List__

    $ http /api/customers/:customerId/contacts

__Get__

    $ http /api/customers/:customerId/contacts/:id

__Create__

    $ http -f POST /api/customers/:customerId/contacts first_name="Scatman" last_name="John" email="imthescatman@scatman.com"

__Update__

    $ http -f PUT /api/customers/:customerId/contacts/:id email="john@scatman.com"

__Delete__

    $ http DELETE /api/customers/:customerId/contacts/:id


### Orders

__List__

    $ http /api/customers/:customerId/orders

__Get__

    $ http /api/customers/:customerId/orders/:id

__Create__

    $ http -f POST /api/customers/:customerId/orders products[4]="myappdomain.com" products[7]="My App Instance"


### Transactions

__List__

    $ http /api/customers/:customerId/transactions

__Get__

    $ http /api/customers/:customerId/transactions/:id


### Products

__List__

    $ http /api/customers/:customerId/products

__Get__

    $ http /api/customers/:customerId/products/:id


### Payment Methods

__List__

    $ http /api/customers/:customerId/paymentmethods

__Get__

    $ http /api/customers/:customerId/paymentmethods/:id

__Create__

To use an existing contact, simply provide a contact ID via contact=:id. To create a new contact, provide an array of data (as shown below).

    $ http -f POST /api/customers/:customerId/paymentmethods account[number]="6011000000000012" account[expiration_month]="04" account[expiration_year]="18" contact[first_name]="David" contact[last_name]="Greene" contact[address]="4444 Wisteria Ln." contact[city]="Edmondton" contact[state]="OK" contact[zip]="73071" contact[country]="US"

__Update__

All account info must be provided when updating a payment method. To use a different contact, simply provide a contact ID via contact=:id. To update the payment method's existing contact info, all contact information must be provided (as shown below).

    $ http -f PUT /api/customers/:customerId/paymentmethods/:id account[number]="6011000000000012" account[expiration_month]="04" account[expiration_year]="22" contact[first_name]="David" contact[last_name]="Greene" contact[address]="4444 Wisteria Ln." contact[city]="Edmondton" contact[state]="OK" contact[zip]="73071" contact[country]="US"

__Delete__

    $ http DELETE /api/customers/:customerId/paymentmethods/:id


### Endpoints

__List__

The Endpoints API returns all available Volcano APIs. Checkout the [Endpoints & SDKs](../Endpoints-&-SDKs) wiki page for more information.

    $ http /api/endpoints
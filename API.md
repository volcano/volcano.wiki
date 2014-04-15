An API key can be easily created via the control panel. You'll need to save it to fuel/app/config/development/db.php for local testing and specify an api_key param for production requests.

The examples below are just that - _examples_. Take a look at the API controllers and validation classes for full details. The API will respond appropriately if any required parameters are missing.

Don't forget to include your domain for the request URIs below!

Sellers
-------

__Get__

    $ http /api/sellers/:id

__Create__

    $ http -f POST /api/sellers name="Company ABC" contact[company_name]="Company ABC, Inc" contact[email]="support@companyabc.com"

__Update__

    $ http -f PUT /api/sellers/:id name="Company XYZ"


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

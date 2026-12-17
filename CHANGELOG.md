### 5.8.13
* fix Klarna user lookup by email not respecting mall users
* fix missing shop id in Klarna validate order url

### 5.8.12
* fix changes in order data after KEX session creation (e.g. shipping cost changed) breaking the finalize call
* reset Klarna Express data when leaving checkout, also add CMS pages to whitelist so ToC and withdrawal pages don't break checkout
* fix wording of delivery options headline
* fix switch from Klarna Express to Amazon causing a server error
* clean up possibly existing previous delivery address when processing klarna express data

### 5.8.11
* added checks to prevent possible doubling of orders
* fix KlarnaAuthCallbackEndpoint Url

### 5.8.10
* fix mangling of capture failed error message

### 5.8.9
* fix external payment using the generated Packstation delivery set

### 5.8.8
* fix session state: remove keborderpayload on error or after completing the purchase

### 5.8.7
* restore compatibility with OXID 6.1

### 5.8.6
* cancel OSC PayPal Express session when entering Kustom checkout
* fix external payments with oe paypal
* fix array as query param in CountryList-selections

### 5.8.5
* add geoip logic for user country
* add translations

### 5.8.4
* fix order::execute failing (e.g. due to missing toc acceptance) causing a redirect to the homepage

### 5.8.3
* fix id not being set during user exists check if user is fake

### 5.8.2
* add config field for Klarna merchant id

### 5.8.1
* remove dead Klarna Instant Basket feature
* security hardening

### 5.8.0
* fix critical SQL injection vulnerability

### 5.7.0
* fix KEX button design settings
* add rtoken to confirmation-call
* fix multiple orders with the same klarna order id
* fix Kustom-portal link

### 5.6.9
* fix KCO compatibility issue for PayPal OSC Module v2.6.5
* add the selected payment method to the order and order confirmation email for KCO
* fix missing Klarna Badges

### 5.6.8
* expand supported country list with their specific currencies
* add separate supported country list for KCO

### 5.6.7
* fix data collisions if Klarna checkout, Klarna Payments or Klarna Express and PayPal Checkout is opened in two separate tabs
* change Klarna API Url to Kustom API Url and Klarna portal link to Kustom portal link for KCO
* add Klarna Express-Checkout button to cart-page

### 5.6.6
* readd cancel call, when acknowledge is called more than once and order cant be loaded
* fix fakeuser login logic in KCO
* add street_address2 for KEX

### 5.6.5
* fix KEC user handling
* set external_payment_methods and external_checkouts only for KCO

### 5.6.4
* prevent in_array error because of unknown salutation
* fix shop config being used for order specific data

### 5.6.3
* remove cancel call, when acknowledge is called more than once

### 5.6.2
* fix newsletter subscription colliding with KCO fake users
* extract duplicate user update related code 
* fix user being saved without a username

### 5.6.1
* fix incorrect namespace usage
* fix userdata being corrupted when doing kco external payments
* fix KCO colliding with PayPal external Checkout
* fix KlarnaConsts static
* fix new KlarnaOrder

### 5.6.0
* add Apple Pay and Google Pay as external Payment options for Klarna Checkout and device eligibility check for Apple Pay
* fix migrations being unable to access oxNew
* fix osc_paypal and oepaypal compatibility issues

### 5.5.9
* add selected klarna payment type to order

### 5.5.8
* fix _setNumber-method causing module compatability issues

### 5.5.7
* Changes in payment method description
* Fixed on site messaging in admin description

### 5.5.6
* Introducing Billie
* Fixed migration throwing error for missing method
* Fixed KlarnaInstaller resetting after apply-configuration process

### 5.5.5
* Added Klarna Express Checkout

### 5.5.4
* Added migrations 
* Added authorization callback URL for initiate and update session requests
* Fix KCO not working if all countries are assigned implicitly
* Removed constraint for billing and delivery address having to be the same
* Fixed session behavior for B2B

### 5.5.3
* Removed the shop name from the 'User-Agent' in the request
* Added ireland as core country
* Moved documentation to https://wiki.fatchip.de/public/faqklarna
* Added compatibility with Aggrosoft PayPal Plus
* Added license to composer.json
* Move submit event interception to avoid breaking the chain

### 5.5.2
* PHP 8 compatibility for OXID 6.4 use

### 5.5.1
* Fix spelling on new Klarna admin start page DE/EN
* Bugfix: Shipping costs add up
* Update tests to be compatible with OXID 6.3.x
* Update tests to be compatible with PHPUnit8 as well as older versions.

### 5.5.0
* Remove Instant Shopping
* Backend Rebranding
* Bugfix: Order management order item price
* Bugfix: Calculate delivery cost parent call

### 5.4.0
* Add klarna credit card payment method

### 5.3.0
* Order Refund button in admin
* Bugfix: Separate discount blocks for each VAT rate
* PR: OXID module compatibility
* Add Klarna Support for new countries: IT, ES, FR and BE

### 5.2.0
* Packstation implementation for KCO
* Improved configuration options for a B2B and B2C store
* oxDiscout object with negative oxPrice value transferred as surcharge to Klarna API
* Word "Klarna" removed from payment method name on user views: order overview, email
* Improved logging for patch order request

### 5.1.4
* Change Klarna Contact information
* Bugfix: Don't show KCO country selector popup when only one country is active
* Adjust unit tests

### 5.1.3
* Adjust Unit Tests

### 5.1.2
* Adjust Codeception Tests

On-Site Messaging: 
* Field data-purchase_amount was renamed into data-purchase-amount
* Adjust styling on details page and remove from order overview


### 5.1.1
* Remove Klarna homepage banner and teaser
* Remove On-Site Messaging Footer Promotion
* Replace Footer Logo for KP
* Fix Javascript problem when custom theme is in use
* Rename Klarna Payment methods
* Update Pay Now and Pay later translation
* add birthdate and gender to Instant Shopping initialization
* Test and support for OXID 6.2.0 RC 2
* Add support for PHP 7.3 and PHP 7.4

### 5.1.0
* Implementation of Klarna Instant Shopping
* Implementation or Klarna On-Site Messaging
* PaymentGateway implementation for KP
* Bugfix for KCO Ext. Payment PayPal: Salutation, Company or c/o field and billing address lost
* Update of Klarna merchant center URLs in admin backend
* Rename of "Slice it" to "Financing"
* Hide KCO country selector with only one active country

### 5.0.2
* Acknowledge bug fix
* Acknowledge Add proper http response
* Acknowledge unit tests 

### 5.0.1
* KCO codeception tests
* Thank you page iframe fix (when email sending fail)
* Phpunit shopconfvar null oxvarname bug fix

### 5.0.0
* KP Pay Now Split changes
* EU Geoblocking regulation implementation
* KCO: Bugfix for Country list drop-down
* OXID Wave Theme support
* Porting of Selenium Tests to Codeception Framework
* Rewriting of PHPUnit Tests for phpunit Version 6

### 4.3.0
* Added B2B to KCO
* Added support for KP in CH
* Klarna Logs BugFix
* Klarna KCO execute bug fix
* Fix payment incompatibility modules 
* Fatal Errors bug fix
* CH wrong badge fix

### 4.2.2
* Added street_address2/oxaddinfo mapping so c/o or company names will be transmitted from Klarna Checkout to OXID eShop
* Prefill KCO care_of field so oxaddinfo will be transmitted from OXID eShop to Klarna Checkout

### 4.2.1
* Admin general Settings, country select options bugfix
* fixed issue when general terms checkbox was active
* onDeactivate method removed. BugFix for EE
* fixed http client signature

### 4.2.0
* Link BugFix for EE
* Design changes in the admin panel

### 4.1.0
* Added KP B2B feature
* Fixed issue about Amazon Payments integration

### 4.0.1
* Applied some changes to meet OXID module certification requirements

### 4.0.0 
* Initial Release

# Payment Checkout

## Integrating Checkout

Paymentez Checkout, simplifies and secures online payment processing. Quickly integrate Checkout into your site to provide your users with a
streamlined, mobile-ready payment experience that is constantly improving.

The easiest way to integrate Paymentez is via Checkout, an embedded tool that takes care of building an HTML form, validating user input,
and securing your customers' card data. Using Checkout, sensitive credit card information is sent directly to Paymentez, and does not touch
 your server. Paymentez returns to your site a transaction object with the result of the operation.

To see Checkout in action, click the button above, filling in the resulting form with:

* Any random, syntactically valid email address (the more random, the better)
* Any Phone Number, such as 777777777
* Any Card Holder´s Name
* One of [Paymentez's test card numbers](https://paymentez.github.io/api-doc/#test-cards), such as 4111111111111111
* Any three-digit CVC code
* Any expiration date in the future

[View working example >](https://developers.paymentez.com/docs/payments/#checkout)


## Integration

The custom integration requires solid JavaScript skills.

When your page loads, you should create a handler object using `paymentCheckout.modal()`. You can then call `open()` on the handler in
 response to any event. If you need to abort the Checkout process—for example, when navigation occurs in a single-page application,
 call `close()` on the handler.


``` html
<!DOCTYPE html>
<html>
<head>
  <title>Example | Payment Checkout Js</title>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <script src="https://code.jquery.com/jquery-3.5.0.min.js"></script>
  <!--<script src="https://cdn.paymentez.com/ccapi/sdk/payment_checkout_3.0.0.min.js"></script>-->
  <script src="https://cdn.globalpay.com.co/ccapi/sdk/payment_checkout_3.0.0.min.js"></script>
</head>
<body>
<button class="js-payment-checkout">Pay with Card</button>

<div id="response"></div>

<script>
  let paymentCheckout = new PaymentCheckout.modal({
    env_mode: "local", // `prod`, `stg`, `local` to change environment. Default is `stg`
    onOpen: function () {
      console.log("modal open");
    },
    onClose: function () {
      console.log("modal closed");
    },
    onResponse: function (response) { // The callback to invoke when the Checkout process is completed

      /*
        In Case of an error, this will be the response.
        response = {
          "error": {
            "type": "Server Error",
            "help": "Try Again Later",
            "description": "Sorry, there was a problem loading Checkout."
          }
        }
        When the User completes all the Flow in the Checkout, this will be the response.
        response = {
          "transaction":{
              "status": "success", // success or failure
              "id": "CB-81011", // transaction_id
              "status_detail": 3 // for the status detail please refer to: https://paymentez.github.io/api-doc/#status-details
          }
        }
      */
      console.log("modal response");
      document.getElementById("response").innerHTML = JSON.stringify(response);
    }
  });

  let btnOpenCheckout = document.querySelector('.js-payment-checkout');
  btnOpenCheckout.addEventListener('click', function () {
    paymentCheckout.open({
      reference: '8REV4qMyQP3w4xGmANU' // reference received for Payment Gateway
    });
  });

  window.addEventListener('popstate', function () {
    paymentCheckout.close();
  });
</script>
</body>
</html>

```

## Configuration options

Change how Checkout looks and behaves using the following configuration options.

### PaymentCheckout.modal
| Parameter       | Required | Description                                                                                              |
|-----------------|----------|----------------------------------------------------------------------------------------------------------|
| env_mode        | yes      | `prod`, `stg`, `local` to change environment. Default is `stg`                                           |
| onOpen          | no       | `function()` The callback to invoke when Checkout is opened                                              |
| onClose         | no       | `function()` The callback to invoke when Checkout is closed                                              |
| onResponse      | yes      | function([responseObject](#responseObject)) The callback to invoke when the Checkout process is complete |

#### responseObject

When the User completes all the Flow in the Checkout, this will be the response.
``` javascript
{  
   "transaction":{  
       "status":"success", // success or failure
        "id":"CB-81011", // transaction_id
        "status_detail":3 // for the status detail please refer to: https://paymentez.github.io/api-doc/#status-details
   }
}
```

In Case of an error, this will be the response.
``` javascript
{
  "error": {
    "type": "Server Error",
    "help": "Try Again Later",
    "description": "Sorry, there was a problem loading Checkout."
  }
}
```


### PaymentCheckout.open
| Parameter                      | Required | Description                                                                                                                                                      |
|--------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| reference                | yes      | Reference transaction. This is the identifier return for paymentez to call init reference, you need a reference for call.                                                                                                                                                  |


## HTTPS requirements

All submissions of payment info using Checkout are made via a secure HTTPS connection. However, in order to protect yourself from certain
 forms of man-in-the-middle attacks, you must serve the page containing the payment form over HTTPS as well. In short, the address of the
  page containing Checkout must start with `https://` rather than just `http://`.

## Supported browsers

Checkout strives to support all recent versions of major browsers. For the sake of security and providing the best experience to the
 majority of customers, we do not support browsers that are no longer receiving security updates and represent a small minority of traffic.


## Prevent Checkout from being blocked

You can prevent Checkout's popup from being blocked by calling `paymentCheckout.open` when the user clicks on an element on the page.
 Do not call `paymentCheckout.open` in a callback. This design indicates to the browser that the user is explicitly requesting the popup.
  Otherwise, mobile devices and some versions of Internet Explorer will block the popup and prevent users from checking out.
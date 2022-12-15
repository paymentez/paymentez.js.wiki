# Payment Gateway JS SDK
===================

## Language:: [EN](#Description) || [ES](#Descripción)


## Description
Payment Gateway JS SDK is a library that allows developers to easily connect to the Payment Gateway API for to tokenize cards with the most secure level of PCI.


## Installation 
You will need to include the SDK dependency `payment_sdk_stable.min.js` into your webpage specifying "UTF-8" like charset.

```html
<!-- PG JS SDK -->
<script src="https://cdn.paymentez.com/ccapi/sdk/payment_sdk_stable.min.js" charset="UTF-8"></script>
```


## Usage

### Generate tokenization reference
Our library allows to you implement the easiest way a form to tokenize cards with us. Our form is dynamic and response for each card, that's mean, you only implement this form for any card type that we support. 

You can implement following the next steps:
1. Create an element to contain the dynamic form.
2. Instance the [PaymentGateway](#PaymentGateway-class) with the required parameters.
3. Generate the tokenization reference with the required data. [generate_tokenize](#generate-tokenize-function)
4. Define the event to execute the [tokenize](#tokenize-function) action.

You only need to create a container and declare when you need that it will be inserted with a dynamic form with all required validations to capture the sensitive data.

```html
<!-- Container styling example -->
<style>
  #payment_example_div {
    max-width: 600px;
    min-width: 400px;
    margin: 10 auto;
  }

  #payment_example_div > * {
    margin: 10 auto;
  }

  .tok_btn:hover {
    cursor: pointer;
  }

  .tok_btn:disabled, #tok_btn[disabled] {
    opacity: .65;
    cursor: not-allowed;
  }

  .tok_btn {
    background: linear-gradient(to bottom, rgba(140, 197, 65, 1) 0%, rgba(20, 167, 81, 1) 100%); /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
    color: #fff;
    width: 80%;
    border: 1px solid rgba(46, 86, 153, 0.0980392);
    border-bottom-color: rgba(46, 86, 153, 0.4);
    border-top: 0;
    border-radius: 4px;
    font-size: 17px;
    text-shadow: rgba(46, 86, 153, 0.298039) 0px -1px 0px;
    line-height: 34px;
    -webkit-font-smoothing: antialiased;
    font-weight: bold;
    display: block;
  }

  #retry_btn {
    display: none;
  }
</style>

<!--1. Create an element to contain the dynamic form.-->
<div id='payment_example_div'>
  <div id='tokenize_example'></div>
  <div id="response"></div>
  <button id='tokenize_btn' class='tok_btn'>Save card</button>
  <button id='retry_btn' class='tok_btn' display='none'>Save new card</button>
</div>

<!-- In this example, the form loads with the page, you can custom with the event you need. -->
<script>
  // Execute immediately
  (function () {
    // === Variable to use ===
    let environment = 'stg';
    let application_code = 'APP-CODE-CLIENT';  // Provided by Payment Gateway
    let application_key = 'app_key_client';  // Provided by Payment Gateway
    let submitButton = document.querySelector('#tokenize_btn');
    let retryButton = document.querySelector('#retry_btn');
    let submitInitialText = submitButton.textContent;

    // Get the required additional data to tokenize card
    let get_tokenize_data = () => {
      let data = {
        locale: 'en',
        user: {
          id: String(Math.floor((new Date).getTime() / 1000)),
          email: 'jhon@doe.com',
        },
        configuration: {
          default_country: 'COL'
        },
      }
      return data
    }

    // === Required callbacks ===
    // Executed when was called 'tokenize' function but the form was not completed.
    let notCompletedFormCallback = message => {
      document.getElementById('response').innerHTML = `Not completed form: ${message}, Please fill required data`;
      submitButton.innerText = submitInitialText;
      submitButton.removeAttribute('disabled');
    }

    // Executed when was called 'tokenize' and the services response successfully.
    let responseCallback = response => {
      // Example of success tokenization.
      //   {
      //    "card": {
      //     "bin": "411111",
      //     "status": "valid",
      //     "token": "2508629432271853872",
      //     "message": "",
      //     "expiry_year": "2033",
      //     "expiry_month": "12",
      //     "transaction_reference": "RB-143809",
      //     "type": "vi",
      //     "number": "1111"
      //   }
      // }

      // Example of failed tokenization. The error format is always the same, only the value of type, help, description changes.
      // {
      //    "error": {
      //       "type": "Card already added: 2508629432271853872",
      //       "help": "If you want to update the card, first delete it",
      //       "description": "{}"
      //    }
      // }
      document.getElementById('response').innerHTML = JSON.stringify(response);
      retryButton.style.display = 'block';
      submitButton.style.display = 'none';
    }

    // 2. Instance the [PaymentGateway](#PaymentGateway-class) with the required parameters.
    let pg_sdk = new PaymentGateway(environment, application_code, application_key);

    // 3. Generate the tokenization form with the required data. [generate_tokenize](#generate_tokenize-function)
    // At this point it's when the form is rendered on page.
    pg_sdk.generate_tokenize(get_tokenize_data(), '#tokenize_example', responseCallback, notCompletedFormCallback);

    // 4. Define the event to execute the [tokenize](#tokenize-function) action.
    submitButton.addEventListener('click', event => {
      document.getElementById('response').innerHTML = '';
      submitButton.innerText = 'Card Processing...';
      submitButton.setAttribute('disabled', 'disabled');
      pg_sdk.tokenize();
      event.preventDefault();
    });
    // };

    // You can define a button to create a new form and save new card
    retryButton.addEventListener('click', event => {
      // re call function
      submitButton.innerText = submitInitialText;
      submitButton.removeAttribute('disabled');
      retryButton.style.display = 'none';
      submitButton.style.display = 'block';
      pg_sdk.generate_tokenize(get_tokenize_data(), '#tokenize_example', responseCallback, notCompletedFormCallback);
    });

  })();

</script>
```
 
### PaymentGateway Class
Contain all functionality to connect with the Payment Gateway and must be instanced with the following parameters: 

| Field              | Description                        | Type   | Required |
| :----------------- | :--------------------------------- |:------ | :------- |
| Environment        | Environment to operate (stg, prod) | String |     X    |
| Application Code   | Provided by the Payment Gateway    | String |     X    |
| Application Key    | Provided by the Payment Gateway    | String |     X    |


### Generate Tokenize function
Execute this function to generate the dynamic form, and insert within the specified container.
Call with the following parameters:

| Field                       | Description                                                                                          | Type     | Required |
| :-------------------------- | :--------------------------------------------------------------------------------------------------- |:-------- | :------- |
| [Tokenize data](#tokenize-data)|                                                                                                   | Object   |     X    |
| Container query selector    | Query selector by identify the html element                                                          | String   |     X    |
| Response callback           | Callback to receive the token                                                                        | function |     X    |
| Incomplete form callback    | Callback to execute when the [tokenize](#tokenize-function) is requested, but the form is incomplete | function |     X    |


### Tokenize function
Execute this function to request the tokenize, this function validate by default all data set by the client in the form. In case the data is incomplete or incorrect, the incomplete form callback will be invoked.

### Tokenize Data

```javascript
    let tokenize_data = {
      locale: 'en',
      user: {
        id: '117',
        email: 'jhon@doe.com',
      },
      configuration: {
        default_country: 'COL',
      }
    }
```

| Field                                   | Description                                                                 | Type   | Required |
| :-------------------------------------- | :-------------------------------------------------------------------------- |:------ | :------- |
| locale                                  | Language to use (pt, es, en)                                                | String |          |
| user.id                                 | Customer identifier. This is the identifier you use inside your application | String |      X   |
| user.email                              | Buyer email, with valid e-mail format                                       | String |      X   |
| configuration.default_country           | Country in format ISO 3166-1 Alpha 3                                        | String |          |
| configuration.icon_colour               | Icons color                                                                 | String |          |
| configuration.use_dropdowns             | Use dropdowns to set the card expiration date                               | String |          |
| configuration.exclusive_types           | Define allowed card types                                                   | String |          |
| configuration.invalid_card_type_message | Define a custom message to show for invalid card types                      | String |          |
| configuration.require_billing_address.  | Use billing address                                                         | Boolean|          |
| configuration.require_cellphone.        | Use phone number                                                            | Boolean|          |

# This is how to add a agree to terms button to the additional payment options.

## Step 1
### shipping-paypal-modal-content.liquid

Create a snippet named shipping-paypal-modal-content.liquid and add the following code:
```
<div class="shipping-paypal-message-background hidden">
  <div class="shipping-paypal-message-modal hidden">
    <div class="close_shipping-paypal-modal">
      <i class="fa fa-times" aria-hidden="true"></i>
    </div>

    <img class="col-md-7" src="{{ 'cart-shipping-popup-image.jpg' | asset_url }}">
    <div class="col-md-5" style="margin-top: 50px;">
      {% if settings.show-agree-with-terms-and-conditions-checkbox %}
        <p style="float:none; text-align:left; clear: both; margin: 10px 12px;">
          <input type="checkbox"  id="agreed" />
          <label for="agree" style="display: inline;">{% include '__localize' with 'I agree with the terms and conditions.' %}</label>
        </p>
      {% endif %}

      <a href="/cart" class="btn btn-primary" />Continue Shopping</a>
      <form action="/cart" method="post" id="cart">
        {{ content_for_additional_checkout_buttons }}
      </form>
    </div>
  </div>
</div>
```
## Step 2
### shipping-modal-paypal-button.liquid
Create a snippet named shipping-modal-paypal-button.liquid and add the following code: 
````````
<br /><a class="open_shipping-paypal-message-modal btn btn-primary btn-main" href="#" style="background: #ffc439; color:#fff; border-color:#ffc439;"><i class="fa fa-paypal"></i> PayPal</a>
<script type="text/javascript">
  $('.open_shipping-paypal-message-modal, .close_shipping-paypal-modal').click(function(){
          $('.shipping-paypal-message-modal, .shipping-paypal-message-background').toggleClass('hidden');
  });
</script>

{% if settings.show-agree-with-terms-and-conditions-checkbox %}
	<script>
		$(document).ready(function() {
	    	//set initial state.
			$('#agreed').mousedown(function() {

			    if (!$(this).is(':checked')) {
			    	$('.additional-checkout-button--paypal, .additional-checkout-button--paypal-express').addClass('enable');
			    } else {
			    	$('.additional-checkout-button--paypal, .additional-checkout-button--paypal-express').removeClass('enable');
			    	
			    }
			});
		});
	</script>
{% endif %}


<style type="text/css">
	.hidden {
	  display: none !important;
	}
	.shipping-paypal-message-background {
	    background: #000000cf !important;
	    width: 100% !important;
	    height: 100% !important;
	    display: block;
	    position: fixed;
	    z-index: 222;
	    top: 50px;
	}	
	.shipping-paypal-message-modal {
	    width: 100%;
	    background: #fff;
	    border: 5px double #333;
	    padding: 15px;
	    margin-bottom: 20px; 
	    overflow: hidden;
	    clear: both;
	    color: #333;
	    text-transform: uppercase;
	    display: block;
	    text-align: center;
	    text-decoration: none;
	    position: absolute;
	    top: 70px;
	    position: fixed;
	    width: 80%;
	    left: 10%;
	    z-index: 999;
	} 
	.shipping-paypal-message-modal .btn-primary {
		float: left;
	}
	.shipping-paypal-message-modal form {
		/*width:80%;*/
	}
	.view-cart-btn span {
	  color: #acacac;
	  font-style: oblique;
	}
	a.view-cart-btn:hover {
	  opacity: .8;
	}	
	.close_shipping-paypal-modal i.fa.fa-times {
	    color: black !important;
	    float: right !important;
	    font-size: 26px !important;
	}
	.additional-checkout-button--paypal,
	.additional-checkout-button--paypal-express {
		opacity: 0.7;
		pointer-events: none;
		float: left;
	}
	.additional-checkout-button--paypal.enable,
	.additional-checkout-button--paypal-express.enable {
		opacity: 1;
		pointer-events: auto;
	}
	/*Hides default checkout button*/
	input.btn.btn-primary.btn-block.btn-main {
	    display: none;
	}

	.form-actions p {
	    display: none;
	}
	@media (max-width:767px) {
		.additional-checkout-button--paypal,
		.additional-checkout-button--paypal-express {
			margin-top:10px;
		}
	}
</style>
````````

## Step 4
### cart.liquid
At the very top of the cart.liquid file add the following code:

``{% include 'shipping-paypal-modal-content' %}``

## Step 5
### FIND


Open cart.liquid and Find the following code:
```
{% if additional_checkout_buttons %}
    <div class="additional-checkout-buttons">
        <span class="text-muted">or</span>
        {{ content_for_additional_checkout_buttons }}
    </div>
{% endif %}
```


### REPLACE
Replace that code with the following:
```
          {% if additional_checkout_buttons %}
              <div class="additional-checkout-buttons">
                  <span class="text-muted">or</span>
                  {% if settings.enable-cart-paypal-popup %}
                      {% include 'shipping-modal-paypal-button' %}
                  {% else %}
                  </br>
                   {{ content_for_additional_checkout_buttons }}   
                  {% endif %}
              </div>
          {% endif %}
```
## JSON SETTINGS
### settings_schema.json

Open settings_schema.json and find the value with Cart (like the code below).

```
  {
    "name": "Cart",
    "settings": [
```

Below that code add the following:

```
      {
        "type": "checkbox",
        "id": "enable-cart-paypal-popup",
        "label": "Enable cart PayPal popup message",
        "default": true
      },
      {
        "type": "image",
        "id": "cart-paypal-popup-image.jpg",
        "label": "cart paypal popup message image"
      },  
```
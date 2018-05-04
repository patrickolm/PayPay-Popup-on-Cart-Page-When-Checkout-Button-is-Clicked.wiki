# This is how to add a agree to terms button to the additional payment options.

## Create Snippets

### shipping-paypal-modal-content.liquid

Create a snippet named shipping-paypal-modal-content.liquid and add the following code:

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
      {{ content_for_additional_checkout_buttons }}
    </div>
  </div>
</div>


### shipping-modal-paypal-button.liquid
Create a snippet named shipping-modal-paypal-button.liquid and add the following code: This basically replaces the add to cart button and does some popup logic.

`wefewfefw`



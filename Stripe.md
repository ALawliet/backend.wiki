has a no-code checkout component that does a pop-up

or Stripe Elements where you gotta write some code and it will safely collect CC info

PaymentIntent
```
payment method type
amount
currency
```

```
1. click purchase button
2. create PaymentIntent
3. stripe returns new PaymentIntent includes client_secret
4. call stripe.confirmCardPayment
5. pass credit card details and client_secret
```

PaymentInfo
````
amount - use int because it uses the smallest denom e.g. USD is cents so 12.54 = 1254 cents
currency
```

```
@Value
@Transactional
```

confirm the card payment with the method and customer info 
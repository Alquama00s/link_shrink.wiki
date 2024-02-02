# Radix Generator
The prime url generator implemented is ```RadixGeneraor``` this converts the decimal number to a given base using a pre-defined
```CHARACTER_SET```. 

The decimal number initially starts from 0 and each time the generator is called 
it increments the number and converts it to a string which becomes short url.

These auto-generated urls are designed to expire after a fixed interval the start counter tracks this and 
similar to a circular linked list it rounds of once ```end==max```. This way it does not need to query database to
avoid collision.

```max = pow(len(CHARACTER_SET),MAX_URL_LEN)```

This generator is configured to have approx 10^12 generated urls 

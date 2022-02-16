Customer
```
{
    username: string,      // unique, url-safe
    password: string,      // hashed
    phoneNumber: number,   // limited in length
    emailAddress: string,  // use regex
    paymentMethod: ???,    // depends on API implementation
    savedPickupPoints: [PickupPoint]
    orders: [Order]
}
```
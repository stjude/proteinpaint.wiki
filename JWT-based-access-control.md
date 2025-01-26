# Introduction
ProteinPaint employs the secure JSON web token (JWT) method to perform access control.
When enabled, only client requests carrying a valid JWT will be allowed to access a dataset, otherwise the request is denied. 
This is carried out in following three broad steps:

Step 1: A data portal creates and signs a token e.g. upon user log in and access verification.

Step 2: The data portal invokes ProteinPaint client side code bundle by passing the token.

Step 3: ProteinPaint backend receives the request and assess the token to enable access.

The steps are fully explained in sections below.

## Data portal creates token

An external data portal, not ProteinPaint, must create the token.
The portal generates a payload (an JSON object) as below:

```
{
  "datasets":["Dataset_Label"]
}
```

In which "Dataset_Label" is the dataset identifier supported in the ProteinPaint instance backend.

The data portal will sign the toke with a secret that is shared with the ProteinPaint instance. 
To increase security, a "time-based salt" can be used to randomize the secret while ensuring it is synced with ProteinPaint (TODO explain).

The data portal will need to make the token available on the client side to proceed to next step.
 
## Data portal passes token to ProteinPaint

The data portal client side code will invoke ProteinPaint client side code bundle by calling:

```
runproteinpaint({
  host:"https://domain/of/proteinpaintservice",
  holder:<a DIV DOM element>,
  mass:{
    
```

## ProteinPaint accepts token

## Quick example

# Role-based user access control
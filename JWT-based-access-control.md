# Introduction
ProteinPaint employs the secure JSON web token (JWT) method to perform access control.
When enabled, only client requests carrying a valid JWT will be allowed to access a dataset, otherwise the request is denied. 

## Terminologies

* JWT: see [https://jwt.io/](https://jwt.io/)
* Data portal: a separate web page outside of ProteinPaint that will embed the ProteinPaint visualization in it. (lame)
* ProteinPaint instance: a web service running the ProteinPaint container serving a dataset that will be shown on the data portal.

## General steps

* Step 1: A data portal creates and signs a token e.g. upon user log in and access verification.
* Step 2: The data portal invokes ProteinPaint client side code bundle by passing the token.
* Step 3: ProteinPaint backend receives the request and assess the token to enable access.

The steps are fully explained in sections below.

## Set up a ProteinPaint instance



## Data portal creates token

An external data portal, not ProteinPaint, must create the token.
The portal generates a payload (an JSON object) as below:

```
{
  "datasets":["Dataset_Label"]
}
```

In which "Dataset_Label" is the dataset identifier supported in the ProteinPaint instance backend and will be embedded in the data portal with access-controll.

The data portal will sign the toke with a secret that is shared with the ProteinPaint instance. 
To increase security, a "time-based salt" can be used to randomize the secret while ensuring it is synced with ProteinPaint (TODO explain).

The data portal will need to make the token available on the client side for next step.

## Data portal passes token to ProteinPaint

The data portal client side code will invoke ProteinPaint client side code bundle by calling:

```
runproteinpaint({
  host:"https://domain/of/proteinpaintservice",
  holder:<DIV DOM element>,
  mass:{
    state:{
      dslabel:"Dataset_Label",
      genome:"Genome_Name"
    }
  },
  getDatasetAccessToken:()=>{}
})    
```

Required parameters of "runproteinpaint()":

* host: the domain to access the ProteinPaint web service
* holder: a DIV DOM element in which ProteinPaint will render the data visualizations
* mass: a Javascript object to launch the visualization for the dataset identified as "Dataset_Label", as well as its accompanying genome name.
* getDatasetAccessToken: a Javascript callback to return the token string


## ProteinPaint accepts token

## Quick example

# Role-based user access control
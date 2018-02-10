## Introduction

The **GetDeals API** is India's #1 publicly available and completely free-to-use, real-time product discovery and price comparison API.

Gone are the days when you had to look for product feeds for different e-commerce stores. By using the **GetDeals API**, you can get LIVE prices for any product in any category from multiple e-commerce stores in seconds.

## API Credentials

**Note: You will be needing a verified GitHub account for this. Sign up for one now if you haven't already.**

Visit https://getdeals.co.in/developers to get your credentials. Sign in to GetDeals using your GitHub account. Click `Generate Token` to generate a new **GetDeals API** token.

> Only one token is allowed per account. Generating a new token disables the old one.

Your GitHub email address along with the **GetDeals API** token together make up the **GetDeals API** credentials. Note your **GetDeals API** credentials for the next step.

## API Request

You can access the **GetDeals API** by sending your API credentials as headers and other parameters as a GET query string to the API endpoint.

**Endpoint**

* `Method`: GET
* `URL`: https://getdeals.co.in/api/v1/search

**Headers**

* `GD-API-Email`: \<your email address\>
* `GD-API-Token`: \<your **GetDeals API** token\>

**Parameters**

* `q`: A product name to get prices for (**required**: true, **allowed values**: a URL-encoded string)
* `category`: The category you want to limit your search to (**required**: true, **allowed values**: [here](https://github.com/getdeals/website/wiki/GetDeals-API:-Allowed-Values#category))
* `sort`: How to sort the results (**required**: false, **allowed values**: [here](https://github.com/getdeals/website/wiki/GetDeals-API:-Allowed-Values#sort))
* `page`: Search results page number (**required**: false, **allowed values**: any integer >= 1)

### Example Request

This is an example of how to access the **GetDeals API** using AJAX (jQuery):

```
$.ajax( {
  method: "GET",
  url: "https://getdeals.co.in/api/v1/search",
  headers: { 
    "GD-API-Email": "user@domain.com", 
    "GD-API-Token": "qwertyuiopasdfghjklzxcvbnm" 
  },
  data: {
    q: "<product>", 
    category: "<category>",
    sort: "<method>",
    page: "<page>"
  },
  beforeSend: function() {
    /* do something before sending the request.
       example: show a loading indicator */
  },
  success: function( response ) {
    /* request was successful
       do something with the received response
       example: display on page using a loop */
  },
  error: function() {
    /* request was unsuccessful
       example: alert the user of the failure */
  }
} );
```

## API Response

The **GetDeals API** returns a JSON array of objects if successful. The objects are essentially the results (products) of your search query. Every individual result (product) contains the following values:

**Metadata**

* `meta.relevance`: How relevant the result is (mininmum: 0)

**Actual Data**

* `data.store`: Name of the store
* `data.title`: Name of the product
* `data.image`: Image of the product
* `data.link`: Link to the product page on the store's website
* `data.price.mrp`: Original price of the product
* `data.price.sale`: Current price of the product
* `data.price.discount`: Discount percentage
* `data.ratings.count`: Total number of ratings given
* `data.ratings.average`: Average rating (out of 5) for the product

**Note: The link returned by the **GetDeals API** is unique to each user. It is a special link that contains information on how to generate the final affiliate link containing your affiliate ID for that particular store. Do not try to edit the link as it will result in the link not working properly thereby leading to loss of commissions for you.**

### Example Responses

Following is an example of a successful response of the **GetDeals API**:

```
[
  {
    "meta": {
      "rank": 31.8181818182
    },
    "data": {
      "store": "Amazon.in",
      "title": "Apple iPhone X (Silver, 64GB)",
      "image": "https:\/\/images-eu.ssl-images-amazon.com\/images\/I\/41yHmwJxbIL._AA160_QL70_.jpg",
      "link": "https:\/\/getdeals.co.in\/track?data=MTpBbWF6b24uaW46N2U2ZmUwYWM1MWQ4N2I4ZDlhYTRlYTEzZDI0NTc3MTQ=",
      "price": {
        "mrp": "89000",
        "sale": "84500",
        "discount": "5"
      },
      "ratings": {
        "count": "120",
        "average": "4.2"
      }
    }
  }
]
```

If the request was unsuccessful (headers or required parameters are missing or invalid, etc.), the **GetDeals API** responds with the corresponding HTTP error code and a short description of the error.

```
{
  "code": "error",
  "message": "<description of error>",
  "data": {
    "status": <corresponding HTTP error code>
  }
}
```
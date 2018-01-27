### Introduction

The **GetDeals API** is India's #1 publicly available and completely free-to-use, real-time product discovery and price comparison API.

Gone are the days when you had to look for product feeds for different e-commerce stores. By using the **GetDeals API**, you can get LIVE prices for any product in any category from multiple e-commerce stores in seconds.

### API Credentials

**Note: You will be needing a verified GitHub account for this. Sign up for one now if you haven't already.**

Visit https://getdeals.co.in/developers to get your credentials. Sign in to GetDeals using your GitHub account. Click `Generate Token` to generate a new **GetDeals API** token.

> Only one token is allowed per account. Generating a new token disables the old one.

Your GitHub email address along with the **GetDeals API** token together make up the **GetDeals API** credentials. Note your **GetDeals API** credentials for the next step.

### API Request

You can access the **GetDeals API** by sending your API credentials as headers and other parameters as a GET query string to the API endpoint.

**Endpoint**

* `Method`: GET
* `URL`: https://getdeals.co.in/api/v1/search

**Headers**

* `GD-API-Email`: \<your email address\>
* `GD-API-Token`: \<your **GetDeals API** token\>

**Parameters**

* `q`: A product name to get prices for (**required**: true, **allowed values**: a URL-encoded string)
* `category`: The category you want to limit your search to (**required**: true, **allowed values**: [here](https://github.com/getdeals/website/wiki/GetDeals-API:-Allowed-Values#Category))
* `sort`: How to sort the results (**required**: false, **allowed values**: [here](https://github.com/getdeals/website/wiki/GetDeals-API:-Allowed-Values#Sort))
* `page`: Search results page number (**required**: false, **allowed values**: any integer >= 1)

### API Response

The **GetDeals API** returns a JSON array of objects if successful. The objects are essentially the results (products) of your search query. An example of a successful response is given below.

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
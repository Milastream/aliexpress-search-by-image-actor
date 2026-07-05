[Aliexpress Search By Image Actor](https://apify.com/freecamp008/aliexpress-search-by-image-actor?fpr=data)

## AliExpress Search by Image

This Actor allows you to search for products on AliExpress by providing an image URL.
It calls a third-party AliExpress search-by-image API, processes the response, and returns product details with encrypted product links.

---

## How it works

1. Provide an input JSON containing the `imageUrl` parameter.
2. The response is transformed into a custom format including:

- Product title, price, images, vendor, price history, ratings, shipping details, and more.

---

## Input

The input must be a JSON object with the following property:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| imageUrl | string | Yes | URL of the image to search. |

Example input (`input.json`):

```
{
  "imageUrl": "https://example.com/image.jpg"
}
```

---

## Output

The output is saved to the default Apify Dataset and contains an array of product objects with fields such as:

- `productLink`
- `productImage`
- `price`
- `productTitle`
- `rating`
- `orderCount`
- `description`
- and more.
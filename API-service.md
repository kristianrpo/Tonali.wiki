# Description
The API provides a list of products available in stock, including relevant information such as id, product name, product image, price, brand, description, quantity in stock, product rating and link to view individual details.
The response format is JSON, allowing easy integrations with third-party applications.

**URL Base**
```bash
http://34.71.100.126/public/api/products
```

# Available Endpoints

## List Products in Stock
### Description
This endpoint returns a list of products available in stock, i.e. those with a quantity greater than zero.

### Endpoint
```bash
GET /api/products
```

### Request example
```bash
GET http://34.71.100.126/public/api/products
```

### Successful Response
```php
[
    {
        "id": 1,
        "name": "Matte Lipstick",
        "description": "Long lasting lipstick",
        "price": 35000,
        "stock_quantity": 20,
        "url": "http://34.71.100.126/public/products/1"
    },
    {
        "id": 2,
        "name": "Liquid Base",
        "description": "Complete coverage",
        "price": 80000,
        "stock_quantity": 10,
        "url": "http://34.71.100.126/public/products/2"
    }
]
```

## Product Details
### Description
This endpoint returns the complete details of a specific product, uniquely identified by its ID. The information includes all relevant attributes of the product, such as its name, description, price, images, and any other associated features.

### Endpoint
```bash
GET /api/products/{id}
```

### Query Parameters

| Parameter  | Type      | Description                                                                | Required |
|------------|-----------|----------------------------------------------------------------------------|-----------|
| id         | Int       | Defines the id number of the product for which we want to see the details. | Yes     |


### Request example
```bash
GET http://34.71.100.126/public/api/products/1
```

### Succesful Response
```php
{
  “id”: 1,
  “name”: “Matte Lipstick”,
  “description”: “Long lasting lipstick”,
  “price”: 35000,
  “stock_quantity”: 20,
  “url”: “http://34.71.100.126/public/products/1”
}
```

## Product Pagination
### Description
The API supports a dynamic pagination functionality that allows external customers to specify how many products they wish to receive per page. This facilitates the management of large volumes of data and optimizes request performance.

### Endpoint
```bash
GET /api/products/paginate
```

### Query Parameters

| Parameter  | Type      | Description                                                                                 | Required |
|------------|-----------|---------------------------------------------------------------------------------------------|-----------|
| per_page   | Int       | Defines the number of products to be displayed per page. If not sent, the default value is 10. | No     |
| page       | Int       | Defines the page number. If not sent, the default value is 1.                               | No        |

### Application Examples
**No dynamic pagination (default values)**
```bash
GET /api/products/paginate
```

**With dynamic pagination**
```bash
GET /api/products/paginate?per_page=2
```

**With dynamic pagination and specifying page numbers**
```bash
GET /api/products/paginate?per_page=2&page=2
```

### Successful response
```php
{
  “data": [
    {
      “id": 1,
      “name": ‘Foundation’,
      “price": 25000,
      “url": ”http://34.71.100.126/public/products/1”
    },
    {
      “id": 2,
      “name": ‘Matte Red Lipstick’,
      “price": 15000,
      “url": ”http://34.71.100.126/public/products/2”
    }
  ],
  “meta": {
    “current_page": 2,
    “last_page": 10,
    “per_page": 2,
    “total": 20
  }
}
```

### Fields in 'meta':
**meta:** Pagination Information
- **current_page:** Current page.
- **last_page:** Last page available.
- **per_page:** Number of products per page.
- **total_products:** Total products available in stock.

# How to Consume the API

## 1. Configure an HTTP Client
You can use tools such as:

- **Postman:** To make requests manually.
- **cURL:** From the command line.
- PHP (or any other language) to integrate it into your application.

## 2. Make a GET Request
**Example with cURL:**
```bash
curl -X GET http://34.71.100.126/public/api/products
```

## 3. Manage the Response
- If the response is 200, you will process a JSON with the list of products.
- If there is an error, be sure to check the URL.

**PHP example using cURL**
```php
<?php

// Product API URL
$url = “http://34.71.100.126/public/api/products”;

// Initialize cURL
$ch = curl_init();

// Configure cURL options
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true); // Return the result instead of printing it.

// Execute the request
$response = curl_exec($ch);

// Handle cURL errors
if (curl_errno($ch)) {
echo “Error in cURL request: “ . curl_error($ch);
curl_close($ch);
exit;
}

// Close the cURL connection
curl_close($ch);

// Decode the JSON response
$data = json_decode($response, true);
```

After this, you can manage the data as you require.
**Example:**

```php
// Check if the response is valid
if ($data && isset($data['data'])) {
  echo “List of available products:\n”;

  //Display product information
  foreach ($data['data'] as $product) {
    echo “ID: ‘ . $product[’id'] . “\n”;
    echo “Name: ‘ . $product[’name'] . “\n”;
    echo “Description: ‘ . $product[’description'] . “\n”;
    echo “Price: $” . $product['price'] . “\n”;
    echo “Quantity in Stock: ‘ . $product[’stock_quantity'] . “\n”;
    echo “URL: “ . $product['url'] . “\n”;
  }
} else {
    echo “Error processing API response.\n”;
}
```

## 4. Test the Product Links
In each product, a url field is included that allows you to redirect to the product detail page.
**Example:**
Visit `http://34.71.100.126/public/products/1` in your browser or HTTP client.


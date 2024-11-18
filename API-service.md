# Description
The API provides a list of products available in stock, including relevant information such as id, product name, product image, price, brand, description, quantity in stock, product rating and link to view individual details.
The response format is JSON, allowing easy integrations with third-party applications.

**URL Base**
```bash
http://34.71.100.126/public/api/products
```

# Available Endpoints

## List Products in Stock

- **URL:** `/api/products`
- **HTTP Method:** `GET`
- **Description:** Returns a list of products available in stock.

**Request example:**

```bash
GET http://34.71.100.126/public/api/products
```

**Succesful Response (200):**

```bash
[
    {
        "id": 1,
        "name": "Labial Mate",
        "description": "Labial de larga duración",
        "price": 35000,
        "stock_quantity": 20,
        "url": "http://127.0.0.1:8000/products/1"
    },
    {
        "id": 2,
        "name": "Base Líquida",
        "description": "Cobertura completa",
        "price": 80000,
        "stock_quantity": 10,
        "url": "http://127.0.0.1:8000/products/2"
    }
]
```

**Status Codes:**
- **200 OK:** Request successful.
- **404 NOT FOUND:** No products in stock or the path is incorrect.
- **500 INTERNAL ERROR SERVER:** Internal server error.

## Product Details

- **URL:** `/api/products/{id}`
- **HTTP Method:** `GET`
- **Description:** Returns the details of a specific product, identified by its ID.

**Required Parameters:**
- **id**: The unique identifier of the product.

**Request example:**
```bash
GET http://34.71.100.126/public/api/products/1
```

**Succesful Response (200):**
```bash
{
  “id”: 1,
  “name”: “Matte Lipstick”,
  “description”: “Long lasting lipstick”,
  “price”: 35000,
  “stock_quantity”: 20,
  “url”: “http://127.0.0.1:8000/products/1”
}
```

**Status Codes:**
- **200 OK:** Successful request.
- **404 NOT FOUND:** Product with the provided ID was not found.
- **500 INTERNAL ERROR SERVER:** Internal server error.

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

### PHP example using cURL
```bash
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

```bash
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


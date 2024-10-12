### Product Search by Name and Brand
This feature allows users to search for products by entering the product name or brand, making it easier to find specific items. 
This feature implementation can be found in the following files:
- **Model**: `Product` in the `search` function, lines 281 to 285.
- **Controllers**: `ProductController` and `AdminProductController`, lines 20 and 23, where user input validation is handled.
- **Routes**: 
  - `/admin/products`, line 7 in `admin/routes`
  - `/products`, line 5 in `product/routes`

### Product Name-Based Autocomplete Suggestions
This feature offers real-time product suggestions as users type in the search bar. It helps improve the search experience by providing autocomplete suggestions based on partial or full product names, allowing users to quickly find relevant items.
This feature implementation can be found in the following files:
- **Model**: `Product` in the `getSuggestionsByName` function, lines 276 to 279.
- **Controllers**: `ProductController` (line 38) and `AdminProductController` (line 41), where the `suggest` method is responsible for returning a JSON response.
- **Routes**: 
  - `/admin/products/suggest` line 8 in `admin/routes`
  - `/products/suggest` line 6 in `products/routes`
- **JavaScript**: `public/js/product/suggestions.js` handles updating the query dynamically.

### Product Filtering by Category, Rating, Price Range, and Stock Quantity
This feature allows users to narrow down their product searches by applying various filters such as category, rating, price range, and stock availability.
The functionality is implemented as follows:
- **Model**: `Product`, the `filter` function is on line 287, which calls `getFilterMethods` on line 301.
- **Controllers**: `AdminProductController` and `ProductController`, where the `filters` variable is defined to indicate which filters will be applied, and the method from the model is invoked after verifying that the filters are set.
- **Routes**: 
  - `/admin/products`, line 7 in `admin/routes`
  - `/products`, line 5 in `product/routes`

### Related Products Section
This feature enhances user engagement by displaying products related to the one being viewed, based on factors such as brand and category.
The related products section is implemented in the following locations:
- **Model**: `Product`, the `getRelatedProducts` method returns products similar in brand and category.
- **Controller**: `ProductController`, the `show` function on line 46 invokes the method to fetch related products on line 61.
- **Routes**: `/products/{id}`, line 7 `product/routes`

### Report Reviews
This feature allows users to report inappropriate or problematic reviews. It enables users to flag reviews for further moderation, ensuring that the review section remains relevant and respectful. The deletion of reported reviews will be managed with AI, which will evaluate the content based on predefined criteria to determine if the review should be removed.
The implementation of the report review functionality is as follows:
- **Model**: `Review`, with the `report` function located on line 131, which handles the response from the language model.
- **Controllers**: `ReviewController`, featuring the `report` method on line 85 and the `validateReport` method on line 94.
- **Routes**:
  - `/admin/reports/{id}`, defined on line 10 in `review/routes`.
  - `/reviews/report/validate/{id}`, defined on line 11 in `review/routes`.
- **Interfaces**: `LanguageModel`, responsible for processing the AI model’s input and output.
- **Services**: `OpenAIService`, which connects to the language model for managing reported reviews.

### Personalized Product Recommendations Based on Colorimetry
This feature allows users to receive personalized product recommendations based on their colorimetry profile, making it easier to find makeup products that best suit their needs and preferences. The recommendations are managed by an AI model that evaluates the user-provided information and suggests suitable products. 
The implementation of this functionality is as follows:
- **Controllers**: `ProductController`, the `recommend` function on line 73 invokes the function to fetch related products based on colorimetry.
- **Interfaces**: `LanguageModel`, responsible for processing the AI model’s input and output.
- **Services**: `OpenAIService`, which connects to the language model for managing product recommendations.
- **Routes**: `/products/recommended`, defined on line 7 in `product/routes`.
# Programming Rules
In this section, we outline the essential programming rules that must be followed in the Laravel project. These rules are designed to ensure that the codebase remains clean, consistent, and easy to maintain. By adhering to these standards, we can avoid common pitfalls and ensure a high level of quality across the entire codebase.

The rules are divided into categories to address different aspects of the project, including controllers, models, views, and routes. Each category contains specific guidelines that developers must follow to ensure that their contributions align with the project's overall architecture standards.

**By following these rules, we not only maintain consistency but also make the development process smoother for everyone involved. Remember, if any of your contributions don't adhere to these rules, the commit may be rejected.**

### Model

- Models attributes must be accessed through their corresponding getters and setters.
- Model methods must have return type and type in their arguments.
- The validations corresponding to the attributes of the model must be performed in the model itself, and not in the controllers.
- The models should be called as defined in the migration, but singular.
- Each Laravel model must define its fillable property. The fillable property is an array that specifies which fields can be mass-assigned. This is important for security, as it prevents mass-assignment vulnerabilities.
- Each model should include a comment at the top that describes its attributes. This includes the data type and its function or purpose within the model. For example:

```
     /**
     * REVIEW ATTRIBUTES
     * $this->attributes['id'] - int - contains the product primary key (id)
     * $this->attributes['rating'] - int - contains the review rating
     * $this->attributes['title'] - string - contains the review title
     * $this->attributes['description'] - string - contains the review description
     */
```

### Views
- Each view must be called under the following structure 'controller_method_name.blade.php' And it must be located inside the folder with the name of the controller that calls it. If the folder with the controller name does not exist, create it inside the views folder and enter all the '.blade.php' associated with that controller there.
- Do not use any PHP code in the views, only the [blade directives][1] or helpers. if you don’t find a directive or helper for a functionality you need to implement in a view file, it is because that functionality should not be implemented in the view.
- Each view created must extend from 'layout.app'.
- Each view must be formatted correctly. you can use the standard HTML formatter to do this.

### Controllers
- Each controller file must follow the naming convention of 'TopicController.php', where 'Topic' is replaced with the specific feature or module the controller manages. 
- Each controller must be associated with a view. Only the controllers are responsible for calling the views.
- Controller methods must have return type and type in their arguments.
- Controllers must not have reusable logic in them.
- Controllers must package in an associative array called 'viewData' all the data to be sent to the view.
- Controller methods should follow a consistent naming convention that aligns with Laravel's resource controller structure whenever possible. For example:
    - index(): Retrieves and displays a list of resources. For example, users.index should show all users.
    - create(): Displays a form to create a new resource. For example, users.create should show the user creation form.
    - store(): Handles the submission of the form to create a new resource. For example, users.store should save the new user to the database.
    - show(): Displays a single resource. For example, users.show should display the details of a specific user.
    - edit(): Displays a form to edit an existing resource. For example, users.edit should show the user editing form.
    - update(): Handles the submission of the form to update an existing resource. For example, users.update should save the changes made to an existing user.
    - destroy(): Deletes a resource. For example, users.destroy should remove a specific user from the database.
### Routes
- Each route must be associated with an alias. This alias should be defined in the following format: 'controller_name.controller_method'. 
- Each route must be associated with a controller method.
- Routes must not have application logic in them.
- Each route must be defined with string-based reference exclusively. For example:

```
Route::get('/reviews/create', 'App\Http\Controllers\ReviewController@create')->name('review.create');
```

### General Recommendations
- Do not repeat any line of code, follow the DRY principle.
- Always use meaningful names for variables, methods, classes, etc.

[1]: https://laravel.com/docs/11.x/blade#introduction

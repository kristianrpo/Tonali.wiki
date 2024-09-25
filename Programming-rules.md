# Programming Rules
In this section, we outline the essential programming rules that must be followed in the Laravel project. These rules are designed to ensure that the codebase remains clean, consistent, and easy to maintain. By adhering to these standards, we can avoid common pitfalls and ensure a high level of quality across the entire codebase.

The rules are divided into categories to address different aspects of the project, including `controllers`, `models`, `views`, `routes` and `migrations`. Each category contains specific guidelines that developers must follow to ensure that their contributions align with the project's overall architecture standards.

**By following these rules, we not only maintain consistency but also make the development process smoother for everyone involved. Remember, if any of your contributions don't adhere to these rules, the commit may be rejected.**

### Model

- Models attributes must be accessed through their corresponding `getters` and `setters`.
- Model methods must have `return type` and `type in their arguments`.
- The `validations` corresponding to the attributes of the model must be performed in the model itself, and not in the controllers.
- Each Laravel model must define its `fillable` property. The fillable property is an array that specifies which fields can be `mass-assigned`. This is important for security, as it prevents mass-assignment vulnerabilities. Additionally, when there are many fields that should be mass-assigned, you can use the `guarded` property instead.
- Do not define the `setId` method in models, as the `id` field should not be `modifiable`.
- Each model should include a comment at the top that `describes` its `attributes`. This includes the data type and its function or purpose within the model. For example:
- All models must include only getters for the `created_at` and `updated_at` fields (setters are not allowed). The return type for these getters must be string.
- Default values for any fields in a record must be `defined` in the model, not in the migration.

```
     /**
     * REVIEW ATTRIBUTES
     * $this->attributes['id'] - int - contains the review primary key (id)
     * $this->attributes['rating'] - int - contains the review rating
     * $this->attributes['title'] - string - contains the review title
     * $this->attributes['description'] - string - contains the review description
     */
```

### Views
- Each view must be called under the following structure `'controllerMethod.blade.php'` And it must be located inside the folder with the name of the controller that calls it. If the folder with the controller name does not exist, create it inside the views folder and enter all the `'.blade.php'` associated with that controller there.
- Do not use any `PHP` code in the views, only the [blade directives][1] or `helpers`. if you don’t find a directive or helper for a functionality you need to implement in a view file, it is because that functionality should not be implemented in the view.
- Each view created must extend from `'layout.app'`.
- Each view must be `formatted` correctly. you can use the standard `HTML formatter` to do this.
- If there are elements in the views that are `repeated` exactly the same `multiple times`, Laravel components must be used to avoid repetitive code.

### Controllers
- Each controller file must follow the naming convention of `'TopicController.php'`, where `'Topic'` is replaced with the specific feature or module the controller manages. 
- Each controller must be associated with a `view` or may `redirect` to a URL. 
- Controller methods must have `return type` and `type in their arguments`.
- Controllers must not have `reusable logic` in them.
- Controllers must `package` in an associative array called `'viewData'` all the data to be sent to the view.
- When controllers perform database queries that involve `loading a model`, `eager loading` must be used in these cases.
- Controller methods should follow a `consistent naming convention` that aligns with Laravel's resource controller structure `whenever possible`. For example: index(), create(), store(), show(), edit(), update(), destroy().

### Routes
- Each route must be `associated` with an `alias`. This alias should be defined in the following format: `'controllerName.controllerMethod'`. 
- Each route must be `associated` with a `controller method`.
- Routes must not have `application logic` in them.
- Each route must be defined with `string-based reference` exclusively. For example:

```
Route::get('/reviews/create', 'App\Http\Controllers\ReviewController@create')->name('review.create');
```

### Migrations
- Migrations must be created through command `line interface`.
- Table fields should always be named using `snake_case`.
- Each migration must have a `single responsibility`, meaning that it should only perform `one task`, such as creating a single table or modifying a specific column


### General Recommendations
- Do not repeat any line of code, follow the `DRY` principle.
- Always use `meaningful` names for variables, methods, classes, etc.
- Every function or method created must have a `return type specified`, and each `argument` must have a `type assigned`.
- Do not leave unused code in the project. (`KISS principle`)

[1]: https://laravel.com/docs/11.x/blade#introduction

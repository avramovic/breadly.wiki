Breadly supports all validation rules its underlying framework supports: [Laravel validation](https://laravel.com/docs/5.5/validation#available-validation-rules)

In addition to this, we have added `absent` validation rule, which means the column should NOT be present in the request data.

    {
        "validation": "required|unique:users,email"
    }

Note that you can't use Laravel's file upload validation as App Inventor uses different way to upload files.
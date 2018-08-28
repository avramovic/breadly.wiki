## Uploading files

`POST /api/<table>/upload/<column>/<id>`

Breadly allows you to upload files to your host, but you can't just upload any file anywhere you want. You can only upload files as attributes to your database tables. For example, by default, `avatar` column of the `users` table accepts uploads, so you can post your file to the following URL to change user's avatar:

`POST /api/users/upload/avatar/1`

By default, the file will be uploaded to `/users/<month><year>/user-1-avatar.[extension]`

Extension will be automatically calculated from uploaded file mime type. You can also specify file name via query param:

`POST /api/users/upload/avatar/1?fileName=avatar.jpg`

The system will automatically take care of duplicate files. It will also delete uploaded files when new ones are uploaded or when rows are deleted from the table.

## Filter examples

### Allow any file uploads:

    { "upload": true }

This is very dangerous, you should always filter file types explicitly:

### Specify allowed mime types:

    {
        "upload": {
            "type": [ "image/jpeg", "application/pdf" ]
        }
    }

### Uploading images

    {
        "upload": {
            "type": "image"
        }
    }

This is a shorthand for three mime types: `image/jpeg`, `image/png` and `image/gif`

### Validating uploaded files

    {
        "upload": {
            "type": "image",
            "validation": {
                "maxFileSize": 200,
                "maxWidth": 1024,
                "minWidth": 300,
                "maxHeight": 768,
                "minHeight": 150,
            }
        }
    }

Max file size is set in kilobytes and image dimensions are set in pixels. All of the validation rules are optional.

### Automatic image resizing

If you want to automatically resize uploaded images, you can do that with the following rules:

    {
        "upload": {
            "type": "image",
            "resize": {
                "method": "fit",
                "width": 300,
                "height": 300
            }
        }
    }

Resizing methods:

* resize - this will simply stretch the image to the defined dimensions
* crop - this will simply crop the image to the defined dimensions (centered)
* fit (default) - this will combine resize and crop so you get the desired dimensions and a largest part of the image visible

If you specify both width and height for resize one of the above methods will be used. If you specify only one dimension, method will be ignored and the image will be widened/heightened to the dimension set, keeping the aspect ratio.
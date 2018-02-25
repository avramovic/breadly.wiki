To hide column from being displayed, you can use this configuration for the field:

    {
        "hidden": true
    }

You can also hide it separately for browsing or reading:

    {
        "hidden": {
            "browse": true,
            "read": false
        }
    }

You can also hide it separately for authenticated or non-authenticated users:

    {
        "hidden": {
            "browse": {
                "user": false,
                "anonymous": true 
            },
            "read": false
        }
    }
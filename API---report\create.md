# create/report
Creates a new report and returns its URL.

## Endpoint
`http://reports.sobotics.org/api/v2/report/create`

## Request

Your request can contain the following data (fields in bold are required):

 - **`appName`** *string*: The name of your app.
 - `appURL` *string*: A url pointing to your app's website.
 - `expiresAt` *string*: The full ISO formatted date and time of when you would like your report to be deleted.
 - **`records`** `object`: An array of `record` objects.

`record` objects can contain the follow data:

 - **`fields`** *object*: An array of `field` objects.

`field` objects can contain the following data:

 - **`id`** *string*: A unique string that identifies this field from others. This field's value must not change if you want a consistent report layout.
 - **`name`** *string*: The name of the field. This text will be displayed next to the field's value for non-special field types.
 - **`value`** *sting*: The data this field represents. This data will be displayed next to the fields's name for non-special field types.
 - `type` *string*: the name of the special type this field represents.

The `type` field tells the API that the `field` object contains special data which needs additional processing before being displayed. The supported values are currently: `answers`, `link`, and `date`.

 - `answers`: This type of field will change colour if the associated question has an accepted answer. The field's `value` must start with an `A` (case-insensitive) to indicate that an answer has been accepted followed by the total number of answers. Example: `A5` tells us there are 5 answers, one of which is accepted. `2` indicates that there are 2 answers in total, neither are accepted.

 - `date` This type of field will display how far away the specified date is. The field's `value` must be in unix epoch format.

 - `link` This type of field will be displayed as a link. The data must be a URL. A `record` can only contain one link field.

Example JSON:

```json
{
    "appName": "My Amazing App v2",
    "appURL": "http://google.com",
    "expiresAt": "2019-02-02T19:34:00.0000000Z",
    "records": [
        {
            "fields": [
                {
                    "id": "link",
                    "name": "This is some text, blah blah blah",
                    "value": "http://google.com",
                    "type": "link"
                },
                {
                    "id": "answers",
                    "name": "Answers",
                    "value": "a3",
                    "type": "answers"
                },
                {
                    "id": "score",
                    "name": "Crapiness",
                    "value": "5/10"
                }
            ]
        },
        {
            "fields": [
                {
                    "id": "link",
                    "name": "This is more text",
                    "value": "http://google.com",
                    "type": "link"
                },
                {
                    "id": "answers",
                    "name": "Answers",
                    "value": "5",
                    "type": "answers"
                },
                {
                    "id": "score",
                    "name": "Crapiness",
                    "value": "3/10"
                }
            ]
        },
        {
            "fields": [
                {
                    "id": "link",
                    "name": "This is even more text, wow!",
                    "value": "http://google.com",
                    "type": "link"
                },
                {
                    "id": "answers",
                    "name": "Answers",
                    "value": "a1",
                    "type": "answers"
                },
                {
                    "id": "score",
                    "name": "Crapiness",
                    "value": "11/10"
                }
            ]
        }
    ]
}
```

Which will then produce [this](https://i.imgur.com/OvmUvv6.png) report.

## Response
If your request is successful, you'll receive the URL of the newly created report.

```json
{
    "reportURL": "http://reports.sobotics.org/r/EvmEHl"
}
```

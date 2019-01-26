# Objects

Simple objects can be added to the content pack by adding an "Objects" entry to your content file. The "Objects" entry is a dictionary containing the ID for your item as the key, and the details about it as the value:

```json
{
    "objects": {
        "candy": {

        }
    }
}
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| -- | -- | *Common properties* |
| Cost | integer | The sale price of the object. |
| Edibility | integer | (Optional) The object's edibility. |
| Category Name | string | (Optional) The name of the category. Default is `"Trash"`. |
| Category Number | integer | (Optional) The number for the category. Default is `-20`. |
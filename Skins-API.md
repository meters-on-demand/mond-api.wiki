How to consume the /skins API

# GET /skins

Example request: 

```sh
curl https://mond.amv.tools/skins?direction=ascending&sort=updatedAt&full_name=/reis/
```

Returns all skins where `full_name` includes "reis", sorted from oldest to newest update.

# Options

Available options. Usage: `?option=value&option=value&option=value` etc.

|option|values|description|default|
|--|--|--|--|
|sort|a field name|which property to sort by|_id|
|direction|ascending \| descending|which direction to sort|descending|
|limit|positive integer|limits the amount of skins returned|0|
|skip|positive integer|combine with limit to paginate|0|




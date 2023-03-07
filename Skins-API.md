# How to consume the MonD API

How to get and search skins in the MonD skins database.

# Data structure:

The structure of a Skin object returned by the API is defined in the [Skin schema](https://github.com/meters-on-demand/mond-api/blob/main/models/Skin.js#LL4-L19). 

# All skins

To get all skins, `GET` https://mond.amv.tools/skins

# Searching

All of the fields are searchable: `?field=value`

To search nested fields like the repository owners name, use dot notation: `?owner.name=reisir`

You can also search with a regex pattern: `?full_name=/.*?mond/`

See [example requests](#example-requests) for more detailed examples.

# Options

Available options. Usage: `?option=value&option=value&option=value` etc.

|option|values|description|default|
|--|--|--|--|
|sort|a field name|which property to sort by|_id|
|direction|ascending \| descending|which direction to sort|descending|
|limit|positive integer|limits the amount of skins returned|0|
|skip|positive integer|how many results to skip|0|

## Pagination

`limit` and `skip` can be combined to paginate the results. If you want `n` results per page, set `limit` to `n` and `skip` to `n * page` where page is the current page, starting from 0.

# Example requests

All skins by a specific user

```sh
curl https://mond.amv.tools/skins?owner.name=reisir
```

All skins with the topic #visualizer

```sh
curl https://mond.amv.tools/skins?topics=visualizer
```

Get the 5th page of all skins sorted by the latest update, with 10 items per page.

```sh
curl https://mond.amv.tools/skins?sort=updatedAt&limit=10&skip=40
```


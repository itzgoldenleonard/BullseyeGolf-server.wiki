This server is a REST API. Here are the routes and what they return. Everything is in the json format.

# User (doesn't require authentication)

<details>  <summary> /user/ <b>(GET)</b> </summary>
Returns an array of all the tournaments on the server in the `ShortTournament` schema.

```json
[
    {
        "db_id": "str",
        "tournament_name": "str",
        "active": "bool",
        "t_start": "int (unix timestamp)",
        "t_end": "int (unix timestamp"
    }
]
```

</details>


<details>  <summary> /user/{db_id} <b>(GET)</b> </summary>
Returns the tournament with the `db_id` from the URI. Uses the `Tournament` schema.

```json
{
    "tournament_name": "str",
    "t_start": "int (unix timestamp)",
    "t_end": "int (unix timestamp"
    "tournament_image": "str",
    "tournament_sponsor": "str",
    "holes": "Hole[]",
}
```

</details>
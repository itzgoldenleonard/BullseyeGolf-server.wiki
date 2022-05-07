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
    "holes": "Hole[]"
}
```

</details>

<details>  <summary> /user/{db_id}/{hole_number} <b>(GET)</b> </summary>
Returns the hole with the `hole_number` from the URI. Uses the `Hole` schema.

```json
{
    "hole_number": "int",
    "hole_text": "str",
    "game_mode": "str (currently unused)",
    "hole_image": "str",
    "hole_sponsor": "str",
    "scores": [
        {
            "player_name": "str",
            "player_score": "float"
        }
    ]
}
```

</details>

<details>  <summary> /user/{db_id}/{hole_number} <b>(POST)</b> </summary>
Submit a score to the hole. Uses the `Score` schema.

```json
{
    "player_name": "str",
    "player_score": "float"
}
```

</details>


# Admin (requires authentication)

<details>  <summary> /admin/{key}/{db_id} <b>(POST)</b> </summary>
Updates the tournament with the `db_id` from the URI. Uses the `Tournament` schema.

```json
{
    "tournament_name": "str",
    "t_start": "int (unix timestamp)",
    "t_end": "int (unix timestamp"
    "tournament_image": "str",
    "tournament_sponsor": "str",
    "holes": "Hole[]"
}
```

</details>

<details>  <summary> /admin/{key}/{db_id} <b>(DELETE)</b> </summary>
Deletes the tournament with the `db_id` from the URI.
</details>
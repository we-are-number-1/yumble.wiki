# Sessions

## Session Model

```
{
    _id: ObjectID,
    truncCode: String,
    isFinished: Boolean,
    preferences: Preference,
    results: [Restaurant]
}
```

## Preference Model

```
{
    location: String,
    distance: Integer,
    cuisines: [String],
    price: [Integer]
}
```

## Restaurant Model

```
{
    name: String
    location: String,
    cuisines: [String],
    price: [Integer],
    numberOfVotes: Integer
}
```

## POST /sessions

Create a new Session and return the sessionId and the truncated sessionId

- **URL Params:** None
- **Example Data Params:**

```json
{
    "preferences": {},
    "results": []
}
```

- **Headers:**
    - **Content-Type:** application/json
- **Success Response:**
    - **Code:** 201
- **Example Content:**

```json
{
  "sessionId": "605334010727e7af37aa2824",
  "truncCode": "a2824"
}
```

## GET /sessions/:id

Get the session object with the provided truncated sessionId

- **URL Params:**
    - Required: id (truncated Id)
- **Example Data Params:** None
- **Headers:**
    - **Content-Type:** application/json
- **Success Response:**
    - **Code:** 200
- **Error Response:**
    - **Code:** 404
        - **Content:**

    ```json
    {
        "message": "Could not find session with that id"
    }
    ```

    - **Code:** 500
- **Example Content:**

```json
{
    "_id": "60534086b68128b3509c0a73",
    "truncCode": "c0a73",
    "isFinished": true,
    "preferences": {
        "location": "Auckland",
        "distance": 10,
        "cuisines": [
            "Thai",
            "Japanese",
            "Chinese"
        ],
        "price": [
            5,
            50
        ],
    },
    "results": []
}
```

## PATCH /sessions/:id

Updates fields on the specified session and returns the updated object

- **URL Params:**
    - Required: id (truncated Id)
- **Example Data Params:**

```json
{
  "isFinished": true,

  "preferences": {
      "location": "Auckland",
      "distance": 10,
      "cuisines": ["Thai", "Japanese", "Chinese"],
      "price": [5, 50]
  },

  "results": [
      {
          "name": "Thai Restaurant",
          "location": "1 Thai Street",
          "cuisine": ["Thai", "Asian Fusion"],
          "price": [10, 20],
          "numberOfVotes": 5
      },
      {
          "name": "Japanese Restaurant",
          "location": "1 Japan Street",
          "cuisine": ["Japanese"],
          "price": [40, 50],
          "numberOfVotes": 3
      },
      {
          "name": "Chinese Restaurant",
          "location": "1 China Street",
          "cuisine": ["Chinese"],
          "price": [20, 30],
          "numberOfVotes": 7
      }
  ]
}
```

- **Headers:**
    - **Content-Type:** application/json
- **Success Response:**
    - **Code:** 200
- **Error Response:**
    - **Code:** 404
        - **Content:**

    ```json
    {
        "message": "Could not find session with that id"
    }
    ```

    - **Code:** 400
    - **Code:** 500
- **Example Content:**

```json
{
    "_id": "60534086b68128b3509c0a73",
    "truncCode": "c0a73",
    "isFinished": true,
    "preferences": {
        "location": "Auckland",
        "distance": 10,
        "cuisines": [
            "Thai",
            "Japanese",
            "Chinese"
        ],
        "price": [
            5,
            50
        ],
    },
    "results": [
        {
            "name": "Thai Restaurant",
            "location": "1 Thai Street",
            "cuisine": [
                "Thai",
                "Asian Fusion"
            ],
            "price": [
                10,
                20
            ],
            "numberOfVotes": 5
        },
        {
            "name": "Japanese Restaurant",
            "location": "1 Japan Street",
            "cuisine": [
                "Japanese"
            ],
            "price": [
                40,
                50
            ],
            "numberOfVotes": 3
        },
        {
            "name": "Chinese Restaurant",
            "location": "1 China Street",
            "cuisine": [
                "Chinese"
            ],
            "price": [
                20,
                30
            ],
            "numberOfVotes": 7
        }
    ]
}
```
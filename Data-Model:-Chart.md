
## What the model will look like:

The model for the chart data will be an object that looks like this:

```
{
    "date": "YYYY-MM-DD",
    "data": {
      "Career": 6,
      "Finance": 8,
      "Personal Growth": 9,
      "Health": 10,
      "Family": 4,
      "Relationships": 5,
      "Social Life": 7,
      "Attitude": 4
    },
    "id": "string",
    "appUserId": "string"  
}
```

## Data Relation

This data model  will have a relation to the user model. The relation will be created via loopback and it will be a hasMany relation. This means that each user model instance will "own" lots of chart model instances that look like the example above. I'm pretty sure that a get request for all instances of the model will return an array of them, which will be really nice for displaying in the view via ngFors and loops, etc.

## Data Flow

So this is how the data is gonna flow through the app:

1. User logs in and an HTTP Get request gathers the user's array of charts, like the example above, and it is copied locally in a chart provider file.
2. User goes to the self assessment page to complete their most recent assessment. Upon hitting submit the most recent assessment is submitted to the back end. 
3. User is then routed to the Resources page where the lowest score is provided with a chart of the most recent assessment.
4. History of the user's assessments can be found in the History page.
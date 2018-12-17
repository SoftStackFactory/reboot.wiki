The data model for the timeline content is formatted into an object with the first properties being about the timeline and the last property being an array.

The properties pertaining to the timeline are:
* lastModified (date)
*  


For the array: 

The main title of the sections for the timeline content have the following properties: 
* title (string)
* checkmark (boolean)
* itemExpand (boolean)
* dot (boolean)
* topLevel (boolean) - to isolate styling 
* areAllStepsCompleted (boolean) - conditional property assigned during trackProgress function (see component wiki) for visual user feedback upon completion of category
* children (array)

The children of each section determines the content for that section. The children have the following properties: 
* title (string)
* checkmark (boolean) - only children of children have checkmarks (to-do items)
* children (array) - this is where the to-do items live

For the main section titles, the itemExpand boolean is so that the user can expand that section. The dot is for the blue dot on the left of each title. The checkmark boolean is always false for the title.

For the children, the very last children of the content (meaning that that item has an empty array for the children property) is the to do items for the timeline. The checkmark boolean is always true for the last children. 

Example:
```
timeline = 
{
    "lastModified": date,
    "content": array =
    [
        {
            "title": 'Getting Out',
            "itemExpand": "false",
            "dot": "true",
            "topLevel": "true",
            "areAllStepsCompleted": "false",
            "children": [
                {
                    "title": 'Understanding the process of separating',
                    "checkmark": "false",
                    "children": [
                        {
                            "title": 'Find out your separation date',
                            "checkmark": "true",
                            "completed": "false",
                            "children": []
                        }
                    ]
                }
            ]
        }
    ]
}


```
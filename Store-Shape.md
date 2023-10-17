## store shape

```
store = {
    session: {},
    users: {
        allUsers: {
            [userId]: {
               userData
            }
        },
        singleUser: {
            userData
        }
    }
    recipes: {
        allRecipes: {
            [recipeId]: {
                recipeData
            }
        },
        singleRecipe: {
            recipeData,
            Author: {
                authorData
            }
            bookmark_user_ids: 
                [bookmark_user_ids]
        }
    },
    comments: {
        recipeComments: {
            [commentId]: {
                commentData,
                Author: {
                    authorData
                }
            }
        }
    }
  };
  
```
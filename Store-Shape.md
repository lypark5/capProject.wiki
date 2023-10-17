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
        },
        currentUserRecipes: {
            [recipeId]: {
                recipeData
            }
        }
    },
    comments: {
        userComments: {
            [commentId]: {
                commentData,
                Author: {
                    authorData
                },
                Recipe: {
                    recipeData
                }
            }
        },
        recipeComments: {
            [commentId]: {
                commentData,
                Author: {
                    authorData
                }
            }
        }
    },
  };
  
```
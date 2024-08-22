# User Stories
## 1. Recipes

***

### **Create Recipes**

- As a logged-in user, I want to be able to create new recipes.
  - When I'm on the `/recipes/new` page:
    - I can fill out a form with details like the recipe name, ingredients, instructions, and nutritional information.
    - I can submit the form to add the recipe to the collection.
  - **So that** I can keep track of my cooking ideas and share them with others.

### **View Recipes**

- As a logged-in or logged-out user, I want to be able to view recipes.
  - When I'm on the `/recipes` or `/recipes/:id` page:
    - I can see a list of available recipes or view the details of a specific recipe.
  - **So that** I can browse cooking ideas and find inspiration.

### **Update Recipes**

- As a logged-in user, I want to be able to edit my recipes.
  - When I'm on the `/recipes`, or `/recipes/:id` pages:
    - I can click an "Edit" button to update the details of a recipe I have created.
  - **So that** I can make improvements or corrections to my recipes.

### **Delete Recipes**

- As a logged-in user, I want to be able to delete my recipes.
  - When I'm on the `/recipes`, or `/recipes/:id` pages:
    - I can click a "Delete" button to permanently remove a recipe from my collection.
  - **So that** I can manage my recipe collection and remove any that I no longer want.

---

## 2. Meal Plans

***

### **Create Meal Plans**

- As a logged-in user, I want to be able to create new meal plans.
  - When I'm on the `/meal-plans/new` page:
    - I can select recipes and assign them to specific days or meals (e.g., breakfast, lunch, dinner).
    - I can submit the form to save the meal plan.
  - **So that** I can organize my meals for the week and simplify my cooking routine.

### **View Meal Plans**

- As a logged-in user, I want to be able to view my meal plans.
  - When I'm on the `/meal-plans` or `/meal-plans/:id` page:
    - I can see a list of my meal plans or view the details of a specific meal plan.
  - **So that** I can easily access and follow my planned meals.

### **Update Meal Plans**

- As a logged-in user, I want to be able to edit my meal plans.
  - When I'm on the `/meal-plans`, or `/meal-plans/:id pages:
    - I can click an "Edit" button to make changes to my meal plans.
  - **So that** I can adjust my plans as needed, such as swapping out recipes.

### **Delete Meal Plans**

- As a logged-in user, I want to be able to delete my meal plans.
  - When I'm on the `/meal-plans`, or `/meal-plans/:id` pages:
    - I can click a "Delete" button to remove a meal plan from my collection.
  - **So that** I can manage my meal planning and remove any outdated or unnecessary plans.

---

## 3. Shopping Lists

***

### **Create Shopping Lists**

- As a logged-in user, I want to be able to create shopping lists.
  - When I'm on the `/shopping-lists/new` page:
    - I can select recipes from my meal plan, and the ingredients will automatically populate the list.
    - I can submit the form to save the shopping list.
  - **So that** I can easily gather the ingredients I need for my meals.

### **View Shopping Lists**

- As a logged-in user, I want to be able to view my shopping lists.
  - When I'm on the `/shopping-lists` or `/shopping-lists/:id` page:
    - I can see a list of my shopping lists or view the details of a specific list.
  - **So that** I can refer to my lists while shopping.

### **Update Shopping Lists**

- As a logged-in user, I want to be able to update my shopping lists.
  - When I'm on the `/shopping-lists`, or `/shopping-lists/:id` pages:
    - I can click an "Edit" button to add or remove items from my shopping lists.
  - **So that** I can ensure my shopping lists are accurate and up-to-date.

### **Delete Shopping Lists**

- As a logged-in user, I want to be able to delete my shopping lists.
  - When I'm on the `/shopping-lists`, or `/shopping-lists/:id` pages:
    - I can click a "Delete" button to remove a shopping list from my collection.
  - **So that** I can keep my shopping lists organized and remove any that I no longer need.

---

## 4. Ingredients

***

### **Create Ingredients**

- As a logged-in user, I want to be able to add new ingredients to the ingredient database.
  - When I'm on the `/ingredients/new` page:
    - I can enter details such as the ingredient name, type, and nutritional information.
    - I can submit the form to save the ingredient.
  - **So that** I can use these ingredients in my recipes.

### **View Ingredients**

- As a logged-in user, I want to be able to view a list of ingredients.
  - When I'm on the `/ingredients` or `/ingredients/:id` page:
    - I can see a list of all the ingredients I have added or view the details of a specific ingredient.
  - **So that** I can easily reference my ingredients when creating or editing recipes.

### **Update Ingredients**

- As a logged-in user, I want to be able to update my ingredients.
  - When I'm on the `/ingredients`, or `/ingredients/:id` pages:
    - I can click an "Edit" button to modify the details of an ingredient.
  - **So that** I can keep my ingredient database accurate and up-to-date.

### **Delete Ingredients**

- As a logged-in user, I want to be able to delete ingredients from my database.
  - When I'm on the `/ingredients`, `/ingredients/:id`, or `/users/:id/ingredients` pages:
    - I can click a "Delete" button to remove an ingredient from my collection.
  - **So that** I can manage my ingredient list and remove any that I no longer use.
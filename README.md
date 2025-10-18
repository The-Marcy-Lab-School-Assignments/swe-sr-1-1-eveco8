# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, a function is a block of reusable code designed to preform a specific task or calculate a value. 


You can think of a function like a bartender that makes your drinks. When you pay them, it would be like calling the function in JavaScript. Then the input of the function would be the name of the drink you want made. The bartender knowing the process to make the drink and doing it, is like the code in the function. Then the output is the finished drink. 

Check out this example:

```js
const recipe = (drinkName) => {
    if (drinkName === 'margarita') {
        let drink = '1.5 oz tequila, 1 oz orange liquor, and 1 oz fresh lime juice.'
    } else if (drinkName === 'moscow mule') {
        let drink = '2 oz vodka, 4–6 oz ginger beer, and 0.5 oz fresh lime juice.'
    } else if (drinkName === 'aperol spritz') {
        let drink = '3 oz prosecco, 2 oz Aperol, and 1 oz soda water.'
    } else {
        let drink = "Sorry, I don't have that recipe."
    }
return drink 
};

console.log(recipe('margarita')) // 1.5 oz tequila, 1 oz orange liquor, and 1 oz fresh lime juice.

```


    In the example above, we are creating a function called recipe that takes in the name of a drink and gives us the quantities and ingredients to make that drink. 

There are many ways to make a function but the preferred way is to use arrow function syntax. You would make a function using this syntax by first naming your function. In the example, the name of the function is recipe. This is important for later when we want to invoke the function once it's ready to use. 

Then drinkName is the parameter, which is a variable in the function that will hold the input of what we want. The argument is the actual value we put in, which is the specific drink we want. 

Then with the arrow syntax (=>) we go inside the function where we put the code that will execute the task we want to happen. In this case, it will be the recipe for the specific drink. 

Notice how there are multiple blocks of code in the function. Not all of it will run. Within the curly braces ({}) is the code that will run only if the if statement is true. We call this code blocks and they're important because they help with the organization and readability of our function. Once one of the statements is true, we return the variable that holds the output we want, which is the recipe. 

Now that the function is done all that's left is invoking it. We do this when we want the output or result of the function. For the example, it would be the recipe for the drink we want to make. What's cool about functions is that once we have it we don't have to rewrite the code ever again. We just need the name and the argument to get our output which we can use whenever we want, including in another function!


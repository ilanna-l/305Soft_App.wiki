# What is "Thunkable"? 

Thunkable is a user-friendly coding platform that allows individuals that usually have little to no coding experience "code" their own mobile apps for Android and Apple devices. It is centered around drag-and-drop code blocks as well as a wide range of built-in components and features. Thunkable supports the use of a vast amount of APIs and other key services which allows users to add different yet useful functional moving parts like  GPS, social media sharing, and database management to the app. 

We used Thunkable to the best of our ability and created a fully functioning app that uses APIs, cloud-based functions, as well as other complex components. 


# Thunkable Blocks
For the front end of our application, we decided to create the UI using Thunkable's drag-and-drop code platform. For the Thunkable platform, we are able to add components to the UI such as buttons, labels, screens, and more. With the drag-and-drop code blocks, we are able to make these UI components interactive. 

# Thunkable UI
An example of buttons and labels featured in Thunkable's UI can be seen here:
<img width="484" alt="Screenshot 2024-05-08 at 9 15 52 PM" src="https://github.com/ilanna-l/305Soft_App/assets/113469032/5c5364ed-b350-4356-ab43-10dc19ad58ab"></br>
There are many more components such as lists to display data, imagery, and even animations. 

# Thunkable Drag and Drop Code
Rather than typing hundreds of lines of code, Thunkable reduces the coder's fatigue and offers a simple drag and drop method to apply code to UI components. 

For example, when the user clicks the sign-in or sign-up button, they are directed to the appropriate screen:

<img width="578" alt="Screenshot 2024-05-08 at 9 19 10 PM" src="https://github.com/ilanna-l/305Soft_App/assets/113469032/9f7b50d6-7594-428f-9696-71b482452566">

## More features with Thunkable's Drag and Drop Code
Our app features complex functions utilizing the drag-and-drop code blocks featured in Thunkable. 

## signing in
Here is a block code function for signing the user into the app:

<img width="514" alt="Screenshot 2024-05-08 at 9 10 05 PM" src="https://github.com/ilanna-l/305Soft_App/assets/113469032/ecb49230-8ae3-4778-9033-7433058d8719">

## Accessing Firebase through Thunkable's drag-and-drop blocks
The Firebase NoSQL database stores values as objects with keys and values. This can be utilized in the Thunkable blocks to access certain elements, such as checking whether the user is already associated with a household when they try navigating to the "Select Household" screen.

<img width="527" alt="Screenshot 2024-05-08 at 9 10 15 PM" src="https://github.com/ilanna-l/305Soft_App/assets/113469032/be048a46-d823-4160-aaf8-5d463c650902">

## Calling cloud functions in Thunkable
Cloud functions are written using node.js and are called in our code for various reasons, such as generating a random Household ID for when a user creates a household. APIs are used to generate data which is returned as a JSON, where the information is retrieved and used in the Thunkable block code. 

Here is an example of generating a random Household ID:

<img width="714" alt="Screenshot 2024-05-08 at 9 10 22 PM" src="https://github.com/ilanna-l/305Soft_App/assets/113469032/dd3d54ff-25cd-4668-bddf-b96e2712eded">

## Creating objects in the Firebase Database through drag and drop
In this example, we find a user creating an object "grocery" with attributes such as the assigned users, the cost, the description of the grocery, and whether the task is complete or not. This creates an item in the Household's database which will be displayed as a task for the assigned users to complete. 

<img width="660" alt="Screenshot 2024-05-08 at 9 28 49 PM" src="https://github.com/ilanna-l/305Soft_App/assets/113469032/58113e47-21f8-4f37-a66a-b4ed44e80aa4">
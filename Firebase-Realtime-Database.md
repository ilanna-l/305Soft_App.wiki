# What is a Firebase Realtime Database (RTDB)?

A Firebase Realtime Database is a cloud-hosted database where data is stored in JSON (JavaScript Object Notation) format and synced in realtime to every connected client. When you build cross-platform apps Flutter & Firebase, all of your clients can share one realtime database and automatically receive updates with the newest data. This is used to develop useful and organized websites and mobile apps. 

![err](https://github.com/ilanna-l/305Soft_App/blob/main/imgs/BACKEND%20(1).png)


## What Should I Expect from an RTDB?

In essence, anyone using an RTDB should expect...

### Current Updates
* Instead of HTTP requests, which is a request-response situation that is between the client and the server, the realtime database syncs all devices connected to the server to receive updates all at once within seconds at max. This allows streamlined collaboration without the hassle of dealing with old versions, etc. 

### Offline Usability 
* Being connected or completely offline, data inputted is saved locally. When any connection is available, the client device will become up to date with the server's state. 

### Device Accessibility
* It does not matter which device the realtime database is being hosted on. Each device has the same capability as one another with the same security rules and data validation. 

### Organization Between Databases
* Scaling might be a necessary factor for the organization and support on said app. On the _Blaze_ pricing plan, this is possible, where a user can spread specific data into different databases for easy access and management with complete control over security rules and other instances. 

## Formation of Data
As stated in the definition, the data is in JSON format, which is an organized in specific paths for easy navigation.

Here is an altered example of a section from ROOMIE's Firebase RTDB:

```ruby
{
  "Households": {
    "exampleHouseholdID": {
     "chores": ["Clean the bathroom", "Meow at the cat"],
     "groceries": "Pomegranates",
      ...
    }
  }
}
```

`Households` (node) is the accumulation of created households with unique IDs. <br>
`exampleHouseholdID` (object) is a placeholder to choose one randomly generated household ID. <br>
`chores` (field) is under the unique household specific to the chores list. <br>
`groceries` (field) is under the unique household specific to the grocery list. <br>




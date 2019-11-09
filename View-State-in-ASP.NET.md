**View State** is the method to preserve the Value of the Page and Controls between round trips. It is a _**Page-Level State Management technique**_. View State is turned on by default and normally serializes the data in every control on the page regardless of whether it is actually used during a post-back.

### These are the main features of view state:
1. Retains the value of the Control after post-back without using a session.
1. Stores the value of Pages and Control Properties defined in the page.
1. Creates a custom View State Provider that lets you store View State Information in a SQL Server Database or in another data store.
### Advantages of View State
1. Easy to Implement.
1. No server resources are required: The View State is contained in a structure within the page load.
1. Enhanced security features: It can be encoded and compressed or Unicode implementation.
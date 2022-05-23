**OVERVIEW**

After the selection of our team topic and presenting the outline of our project in our first milestone presentation now we are heading towards the next stages of our application development. In this phase, we will showcase how we understood the requirements of the customer, how we integrated those requirements into our application, and the issues we faced in the process.

**REQUIREMENTS**

The main requirement of our customer is to track money by keeping a note of his spending and to achieve that task he categorized his requirements into three parts Essential, Necessary and Nice to have. And he assigned the tasks to be done to every category clearly.

![Requirements-Analysis-Ppt-1](https://user-images.githubusercontent.com/105789154/169482662-44079fdf-fa7c-46bd-9d64-3140997f7f2f.jpg)

**REQUIREMENT ANALYSIS**

After getting in touch with the customer we clearly understood that the essential requirements would be the sine qua non for the application building and we as a team decided to integrate all these essentials into our application in the first stage and the necessary and nice to have features makes the application more dynamic and flexible. We gave it a thought and decided to add these features to the application in the later stages to make the customer happier.

The features that we implemented for basic prototype phase are:  

* Login Module
* Budget Planning: The user is able to set a monthly budget on different categories like food, entertainment, travel, education, etc.Here the user has the provision to edit/delete their entries.
* Adding Expense: User is able to record their expenses and categorize them into different categories available like food, entertainment, travel, education, etc.User is given the provision to add customized notes as per their entries and they can also add the mode of payment and date.Here the user has the provision to edit/delete their entries.
* Filters: Users can view all the entries added by them on this page and they can filter out values based on mode of payment,category,month,amount.


The features that customers needed to be added to the application from the essentials category were different categories to add expenses like food, entertainment etc and adding the date of spending, adding notes to those expenses and mode of payment, and also the filters to search, update and delete the entries he has made.

After going through all the specifications the customer mentioned started developing our application even though we had many wrong assumptions and less clarity at the start we found a way to make more requirements from those wrongly guessed assumptions after meeting up with the customer, and intra-team discussions.

**WRONG ASSUMPTIONS**

After we analyzed the requirements we got from our customer we misunderstood or did not understand some of the specifications and to get clarity on that we as a team engaged with the product owner more and got to know that one more feature can be added to our application with the misinterpreted requirement. One example of that would be the recurring transactions feature which is there in the necessary list and we were not able to understand where to integrate this feature in our application, after getting confirmation from the customer we figured it out and now it has become one of the prime features of the app.

As we are done with analyzing and correcting wrong assumptions, we started our journey based on the user stories.

![User Stories](https://user-images.githubusercontent.com/105789154/169679437-f2a73615-cd12-4723-bd94-6a6eb21d6eda.jpg)

**SYSTEM DESIGN**

In this section, the overview of the application is explained with the help of Use Case Diagrams, Class Diagrams, and Activity Diagrams.

**USE CASE DIAGRAM**
 
![Use Case DIagram](https://user-images.githubusercontent.com/105789154/169682005-b7c80605-d1c6-4203-801c-e91c6da3cf15.jpg)

This use case diagram depicts the possible high-level interactions of the user with the system with which the stakeholders can clearly understand how the system is designed. On the "Login Page" user can log in or signup if he/she is already a user or new user respectively. The "My Budget" user can add a budget by selecting a category of spending and entering an amount. In the "Add spending" field user will be able to create an expense entry by selecting a category, mode of payment, and the date and adding the amount and a note regarding that spending. In the "View Expense" field the user can view all the expenses he/she added depending on the criteria they want.

**CLASS DIAGRAM**

![Class Diagram](https://user-images.githubusercontent.com/105789154/169692818-832e51af-3ac9-4ede-8d76-a010631558d0.jpg)

 
**ACTIVITY DIAGRAM**

![Activity Diagram](https://user-images.githubusercontent.com/105789154/169686245-423cca0a-eaa2-4084-b694-0ac3e6cec17d.jpg)

The activity diagram depicts the behavior of the system. This diagram explains the flow and working of the application. On the login page, the user has to enter the login credentials if he/she is already a user or if they need to register by providing the required details. If a user who is already a  member tries to log in, the details which are stored in the Firebase(Real-time database) which we are using for the app, will be retrieved and login will be made successfully. If not a user they can signup by providing the details, which will be added to Firebase. After successful login, on the main activity page, the user will be able to perform three tasks.

If the user navigates to "Monthly Budget" he/she can create a budget plan by choosing the preset categories and entering the amount with respect to that selected category and later can update or delete an entry that will change the whole budget plan.
In the "Add Spending" field the user can add the expenses by providing details like mode of payment, item, and date of spending and entering a note related to that expense if necessary, which can be updated or deleted if needed.

In the "View Expense" functionality the user can filter the expenses added based on different search categories like mode of payment, category, month, and amount.

As we go forward to make a complete application we have decided to integrate all the requirements provided by the customer.

**WORK FLOW OF THE APPLICATION**

![combine_images](https://user-images.githubusercontent.com/105789154/169740906-f0511e8a-afec-48ad-a593-b06740d61841.jpg)









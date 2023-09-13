>  Software Requirements Specifications - IE BANK CORP
1. Introduction
2. Constrains
3. General System Description
- a) System
- b) System Architecture design
- c) Release strategy & environments design
4. Functional requirements
5. Interface requirements
6. Non-functional requirements
a. System maintenance and support
7. Software modelling
- a) Use Case and Sequential model
- b) Class model
- c) Database modelling
8. Software Quality Assurance (SQA) requirements
- a) Test plan

# 1.Introduction
- The software that we are developping is a bank account management system , and our main goal is to create and develop a webapp with new features .We are developping this software so users can access their accounts and have an easier view of their details with more accesibility.
 
- The main website page shows the list of registered accounts in the bank system , and then upon that , users can search any account , add a new account , update an existing account , and the new feature we are adding to this app is deleting an account from the bank system.

- Our main objectives is to create a nice homepage when users access the root URl of the current website and also an exiting new feature we are adding is the capability of an user to delete an account. 

# 2.Constrains
**Regulatory Compliance**: Comply with financial regulations and data protection laws.

**Security**: Implement robust security measures for data protection.

**Availability and Uptime**: Define acceptable uptime and availability levels.

**Performance**: Specify performance benchmarks and optimization requirements.

**Compatibility**: Ensure compatibility with existing systems and services.

**Data Backup and Recovery**: Plan for data backup and disaster recovery.

**User Interface**: Follow user interface design guidelines.

**Documentation and Training**: Provide user manuals and training materials.

**Scalability**: Plan for future growth and scalability.

# 3. General System Description
## a) System
- This webapp is key for the IE bank corp's innovation and its main role is simplifying account management for users and employees within the asociation 
- The primary users and stakeholders will be the bank customers and the bank employees 
- This app is gonna replace manual account management processes , while reducing paperwork and enhancing efficiency and consistency 
- The main features will be account accesing , account creation and deletion and the viewing of the transactions history within an account 

## b) System Architecture design
- This system has a three-tier architecture , representing a presentation layer , or front-end layer for the user interface AKA the Homepage , a business layer ,or back-end layer , for recieving HTTP requests such as read , add , post , and delete (For processing transactions) , and a data layer or Bank database for storing customer data . 
- Our app will be developped using Vue.js technology for our front-end application , the Python Flask technology for our back-end application and for our data base we are using PostreSQL , one of the best open-source databases for web applications 

<img width="1284" alt="Screenshot 2023-09-10 at 12 59 01" src="https://github.com/cheblimarc4/CS50---Computer-Science-And-AI/assets/85930577/364d0378-b85a-47fa-9400-b780d0724004">

c) Release strategy & environments design
- Our release goal is create or add a new feature to our web application and provide a user-friendly homepage when the user is accessing the root url of the website 
- We are using github to share the code between the team members 
- We want to change and enhance our data-flow diagram in the end of the upgrade

# 4. Functional requirements
- Users should be able to search for their account , view their balance and account details . ( Actions done by providing an ID)
- It must display accurate and up to date information 

- Users should be able to perform actions like adding new accounts , including name and country  , deleting accounts or updating an existing account 

- The system should generate an ID to every user that adds an account

# 5. Interface requirements
- The UI should have a user friendly design with key buttons and functions  
- The App´s UI  is responsive and adapts to different screen sizes and resolutions 
- Users can access their profile and account settings 
# 6.Non-functional requirements
- The app must have a average response time of less than 3 seconds for user interactions 
- The system should handle a minimum of 5000 simultaneous users without a loss in performance 
- Implement strong authentication mechanisms for user log in.
## a. System maintenance and support
- Release software updates and patches to fix bugs and enhance features 
- Provide 24/7 customer support to adress user inquiries and technical issues 
- Back up user data regularly 
- Monitor system performance 
- Add user feedback into the maintenance cycle , to priporitizr updates and enhancements 
# 7. Software modelling
##  a) Use Case and Sequential model

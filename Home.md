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
The software that we are developping is a bank account management system , and our main goal is to create and develop a webapp with new features .We are developping this software so users can access their accounts and have an easier view of their details with more accesibility.
 
The main website page shows the list of registered accounts in the bank system , and then upon that , users can search any account , add a new account , update an existing account , and the new feature we are adding to this app is deleting an account from the bank system.

Our main objectives is to create a nice homepage when users access the root URl of the current website and also an exiting new feature we are adding is the capability of an user to delete an account . 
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
- Our app will be developped using  

<img width="1284" alt="Screenshot 2023-09-10 at 12 59 01" src="https://github.com/cheblimarc4/CS50---Computer-Science-And-AI/assets/85930577/364d0378-b85a-47fa-9400-b780d0724004">


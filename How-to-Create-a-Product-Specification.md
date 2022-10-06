## Introduction
By creating a software design document, your engineering team and other stakeholders can establish expectations for the project before you start development.

Your specification should include:
- Functional Requirements
- System Requirements
- User Interface Diagrams
- Data Flow Diagrams
- Technology Architecture

## Requirements
When designing software, there are several layers of requirements that drive one another.  You start with business requirements and end with functional requirements.

![](https://github.com/jseger/knowledge/blob/main/assets/images/requirements.png?raw=true)

- **Business requirements** describe the high-level business needs, such as carving a market share, reducing customer churn, or improving the customers' lifetime value.
- **User requirements** cover the different goals your users can achieve using the product and are commonly documented in the form of user stories, use cases, and scenarios.
- **Product requirements** describe how the system needs to operate to meet the business and user requirements. They include functional requirements and non-functional requirements.
- **Functional requirements** are product features that developers must implement to enable the users to achieve their goals. They define the basic system behavior under specific conditions. They are aimed to communicate what is expected from the system from a user's perspective.
- **System Requirements** clarify to developers how the system will be implemented in order to deliver the functional requirements.

Here are some examples of clear and simple functional requirements:
- The system must send a confirmation email whenever an order is placed.
- The system must allow blog visitors to sign up for the newsletter by leaving their email.
- The system must allow users to verify their accounts using their phone numbers.

User stories can be a useful tool for deriving requirements with the user in mind. For example:

- _User story: As an existing user, I want to be able to log into my account._

- _Functional requirements:_
  - The system must allow users to log in to their accounts by entering their email and password.
  - The system must allow users to log in with their Google accounts.
  - The system must allow users to reset their password by clicking on "I forgot my password" and receiving a link to their verified email address.
- _System requirements:_
  - The system will consist of a single web application and a document database.
  - The system will store local users in a document database.
  - The system will hash the passwords before persisting.
  - The system will provide an OAuth flow to allow users to log in to the system.  The system will create a local user based on the email claim.
  - The system will send emails via SMTP.

## User Interface Diagrams
Wireframes plus some context can answer 10,000 questions.

## Data Flow Diagrams
Much like UI wireframes, showing how the data flows through the system can mitigate a ton of confusion.

## Technology Architecture
When designing a system or even a new feature, you’ll be implementing one or more pieces of technology.  It is important to disclose every piece of technology used within the system (within reason of course).  You should be able to zoom into any part of the solution and understand what pieces of technology are responsible.

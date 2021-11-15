# Software Requirements Specification of <br> E-commerce web application. 
**Prepared by** <br>
Sahadat Hossain Nirob - 1621007042 <br>
MD. IMRAN HOSSAIN - 1712089642 <br>
Ahmad Samin Shadman - 1811437042 <br>
Shafiul Bashar - 1831446642 <br>
<br>
North South University <br>
Software Engineering (CSE - 327) <br>
15 November 2021 <br>
<br>
## Revision History <br>
<table>
  <tr>
    <th>Revision</th>
    <th>Date</th>
    <th>Author(s)</th>
    <th>Description</th>
     
  </tr>
  <tr>
    <td>1.0</td>
    <td>15.11.2021</td>
    <td>Sahadat Hossain Nirob</td>
    <td></td>
   
  </tr>
  <tr>
    <td>2.0</td>
    <td>15.11.2021</td>
    <td>Shafiul Bashar</td>
    <td></td>
  </tr>
</table>


## Chapter 1 <br>
### Introduction <br>
E-commerce is an emerging model of a new sales and merchandising tool that allows shoppers to participate in every step of their buying decision electronically rather than in a regular store or over the phone (using a physical catalog). An e-commerce website is an information technology method that allows traders, operators, distributors, and marketers to sell products and services, and buyers can make purchases on this website electronically using their mobile phones and computers. This means that an e-commerce site is an online store. <br> 
### 1.1 Purpose <br> 
The primary and basic purpose of e-commerce is business development on the Internet. The business relationship between the company and the consumer will be strengthened through a direct connection between the two parties. As a result, the area of the market can be increased. This is done around the clock, so buyers can always get online help with their products. Since all the information is provided to the customer, the customer can easily choose the best product among all the other alternatives. Customer service is a hot topic as the service can also be performed instantly over the network. The companies focused on customer service to capture the largest share of the market. Companies today are responsible for doubling their customers, which can be achieved by providing value-added services and maintaining quality. As a result, it is also one of the main goals of the company, providing the impetus for sustainable growth in sales and overall profits. <br> 
### 1.2 Intended Audience <br> 
* Developers 
* Project Testers 
* Marketing Department
### 1.3 Intended Use <br> 
Developers: <br> 
Developers can use this SRS to easily understand what their project is, where they need to focus more, what needs to be improved, and if there is scope to add new features for updates. <br> 
Project Testers: <br> 
Testers can use this SRS to test the web application as needed. This makes the tests more structured as it makes it easier for SRS testers to understand where to look and which bugs or bugs to look for. <br> 
Marketing Department: <br> 
The marketing department can use this SRS to get an idea of ​​what they will be promoting, what the features of this project will be, and how these features will benefit their clients or users. <br> 
### 1.4 Product Scope <br> 

This web application will provide user friendly interface to customer. Most important part will be designing and functioning handy control panel for employee and admin.  <br> 
Benefits of this web application: <br> 
* Electronic Commerce can increase sales and decrease costs.
* Advertising done well on the web can get even a small firm’s promotional message out to potential customers in every country in the world.
* Businesses can use electronic commerce to identify new suppliers and business partners.
* Electronic Commerce increases the speed and accuracy with which businesses can exchange information, which reduces costs on both sides of transactions.
* E-Commerce provides buyers with a wider range of choices than traditional commerce because buyers can consider many different products and services from a wider variety of sellers.
* Electronic payments of tax refunds, public retirement and welfare support cost less to issue and arrive securely and quickly when transmitted over the Internet.

Objective of our web application is to: <br> 
* Better environment for admin and registered employees.
* User friendly environment for customers. 

Goals: <br> 
* Providing 24/7 shopping experience. 
* Providing better customer service.
* Customers can pay using the debit/credit card and net banking/merchant which will be secured. 

### 1.5 Risk Definitions <br> 
* If there will be more customers than server capacity, it will cause server traffic.
* For unstable network connection, conversation between User and customer service can be disrupted.  
* Too many server requests is not controllable for the server. 

## Chapter 2 <br> 
### Overall Description <br> 
We are going to build a web application based on e-commerce. This web application is helpful for customers and owners. The owner can easily control this web application from any device, and customers can easily track their product from the web application.
### 2.1 User Classes and Characteristics <br> 
This application is user-friendly. The owner who is the admin and has all access to the web application. There are three types of users. <br> 
* Users can be registered people. 
* Users can be any unregistered person.
* Users can be registered employees.
### 2.2 User Needs <br> 
Any customer can buy any legal product through this web application from anywhere. The owner and registered employee can sell any legal products. The owner can hire any employers to maintain this web application. The registered people can buy and view any product. But unregistered people can only view any product if they want to buy, must be registration completed first. <br> 
### 2.3 Operating Environment <br> 
The operating environment for the e-commerce web application is as listed below. <br> 
* Operating system: Any kind of OS which supports browsing.
* Frontend: HTML, CSS, Bootstrap.
* Database: MySQL.
* Backend: PHP, Laravel Framework.
### 2.4 Constraints <br> 
* We have to finish the project within 2 months.
* If we could be adding Ai, this web application will be more beneficial for the Owner.
### 2.5 Assumptions <br> 
* Users can read and write English.
* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with web browsing and can interact with websites.

## Chapter 3 <br>
### Requirements <br>
### 3.1 Functional Requirements <br>
**1. As a customer** <br>
I want to complete my registration. How can I register to buy products on this website? <br>
<br>
**Confirmation** <br>
<ul>
  <li>Customers need to provide a full name.</li>
  <li>Customers need to provide an email address and ensure the email address is never registered on the website.</li>
  <li>Customers need to provide a valid contact number.</li>
  <li>Setup a strong password.</li>
  <li>Then users need to confirm and receive a confirmation PIN code via email.</li>
  <li>Provide PIN code to ensure registration confirmation. </li>
</ul>
<br>
<b>2. As a customer</b> <br>
Without registration can I view this website? <br>
<br>
<b>Confirmation</b><br>
<ul>
  <li>Unregistered people can only view any product. </li> 
  <li>Unregistered people can’t buy any product without registration. </li>
</ul>
<br>
<b>3. As a customer</b><br>
I want to buy a t-shirt for myself so that I can buy it. <br>
<br>
<b>Confirmation</b> <br>
<ul>
  <li>First, customers need to be logged in. </li> 
  <li>If a customer doesn't have an account they need to register. </li> 
  <li>Then confirm the user's current location. </li> 
  <li>Customers must select a payment method.  </li> 
</ul>
<br>
<b>4. As a customer</b> <br>
I got a damaged product. Can I return my damaged product? <br>
<br>
<b>Confirmation</b> <br>
<ul>
  <li>At first the user needs to press the return option.</li>
  <li>Customer needs to select the return reason.</li>
  <li>Then, the customer needs to confirm the return request.</li>
  <li>After the employee verifies, then return will be confirmed or denied.</li>
</ul>

<br>
<b>5. As a customer</b> <br>
By mistake, I ordered the wrong product. Can I cancel my order? <br>
<br>
<b>Confirmation</b> <br>
<ul>
  <li>Yes. Go to the order list and track your product; which product you want to cancel just press on the product’s cancel button.</li>
  <li>Then the customer needs to confirm the cancellation via PIN code.</li>
  <li>Which PIN code was provided via email.</li>
</ul>

<br>
<b>6. As a customer</b> <br>
I am already eligible for a refund. So, I want to know how the refund process works. <br>
<br>
<b>Confirmation</b> <br>
<ul>
  <li>If the customer confirms prepayment, then cancels the order or returns completed for the damaged product, then the customer is 
  eligible for the refund.</li>
  <li>The refund process works fully automatically.</li>
  <li>The system just needs permission for the refund from the admin.</li>
</ul>

<b>7. As an employee</b><br>
I'm a new employee. I want to know if I can add/delete any product and price increase/decrease any product. <br>
<br>
<b>Confirmation</b> <br>
<ul>
  <li>If the employee is logged into their account, the employer can add and delete any product.</li>
  <li>Yes, employees have the right to price increase/decrease.</li>
</ul>
<br>
<b>8. As an employee</b> <br>
I want to complete my registration by myself. <br>
<br>
<b>Confirmation</b> <br>
<ul>
  <li>Only the admin can open the employee account.</li>
  <li>Even employees have no right to edit their profile.</li>
</ul>

 
### 3.2 Non-Functional Requirements <br>
<b>Performance Requirements:</b>
 
<ul><li>The system must not accumulate high numbers of users without any fault.</li>
<li>Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.</li></ul>
<b>Security Requirements:</b>
<ul><li>System will use a secure database.</li>
<li>Normal users can just read or write information but they cannot edit or modify existing information.</li></ul>
<b>Error Handling:</b>
<ul><li>Browsers must handle expected or unexpected errors in ways that prevent loss in information and long down time periods.</li></ul>
<b>Safety Requirements:</b>
<ul><li>System use must not cause any harm to human users.</li></ul>

<br>
<h2>Appendix A</h2> <br>
<h3>Glossary</h3>
<p><b>SRS:</b> A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.</p>
<p><b>Email:</b> The Message-ID is like a digital fingerprint of a message and is usually added by the mail server that sends your message out on behalf of your mail client.</p>

<p><b>Post code:</b> A postal code is a series of letters or digits or both, sometimes including spaces or punctuation, included in a postal address for the purpose of sorting mail.</p>










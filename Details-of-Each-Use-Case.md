<table>
<tbody>
<tr>
<td width="623">
<p><strong>&nbsp;</strong></p>
</td>
</tr>
</tbody>
</table>
<p><strong>&nbsp;</strong></p>
<p><strong>Title:</strong> Sign up for employees</p>
<p><strong>Actor:</strong> Super admin, employees</p>
<p><strong>Scenario:</strong> The Owner/Super admin will hire employees to work on his E-commerce website. The admin will then register them as employees. The employees will be able to sign in after that.</p>
<p><strong>Exception:</strong></p>
<ol>
<li>No employees were hired.</li>
<li>Required page not found.</li>
<li>No database connection.</li>
</ol>
<p><strong>Pre-condition:</strong></p>
<ol>
<li>The owner/super admin needs to hire employees.</li>
<li>URL of Sign-up page from browser.</li>
</ol>
<p><strong>Post-condition:</strong></p>
<ol>
<li>Successful &ndash; Successfully registered</li>
<li>Unsuccessful &ndash; Failed to register.</li>
<li>Exception &ndash; Stay in same page if possible.</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Sign in.</p>
<p><strong>Actor:</strong> Super admin, employees, registered person, unregistered person.</p>
<p><strong>Scenario:</strong> Anyone who has registered will be able to sign in. The super admin can log in and view the whole website and change anything. The employees can log in and change some things in the site and the users can log in to make purchases.</p>
<p><strong>Exception:</strong></p>
<ol>
<li>Required page not found.</li>
<li>No database connection.</li>
</ol>
<p><strong>Pre-condition:</strong></p>
<ol>
<li>Must be registered.</li>
</ol>
<p>2.URL of login page from browser.</p>
<p><strong>Post-condition: </strong></p>
<ol>
<li>Successful login &ndash; logging in to system.</li>
<li>Unsuccessful login &ndash; Failed to login and show error message.</li>
<li>Exception &ndash; Stay in same page if possible.</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Sign up for users</p>
<p><strong>Actor:</strong> Registered person, unregistered person</p>
<p><strong>Scenario</strong>: Any user can view the products of the site. After viewing the products, if the users want make a purchase, they can add items to the cart. But they have to be registered users. Users can register using email and make purchase from the site. The users will enter their information to make and account.</p>
<p><strong>Exception: </strong></p>
<ol>
<li>No working email.</li>
<li>Required page not found.</li>
<li>No database connection.</li>
</ol>
<p><strong>Pre-condition:</strong> URL of &ldquo;Sign up&rdquo; page.</p>
<p><strong>Post-condition:</strong></p>
<ol>
<li>Successful &ndash; Successfully registered</li>
<li>Unsuccessful &ndash; Failed to register.</li>
<li>Exception &ndash; Stay in same page if possible.</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Item views.</p>
<p><strong>Actor:</strong> Super admin, employees, registered person, unregistered person.</p>
<p><strong>Scenario:</strong> The admin and the employees can view any item and edit their information. They can make it &ldquo;in stock&rdquo;, &ldquo;out of stock&rdquo;. The admin can outright delete and item. The users can also view any item and their price. They can also see if it is stock or not. If they want to purchase an item, they can then add it to their cart.</p>
<p><strong>Exception:</strong></p>
<ol start="2">
<li>Required page not found.</li>
<li>No database connection.</li>
</ol>
<p><strong>Pre-condition:</strong> Need access to the website to view the items.</p>
<p><strong>Post-condition:</strong></p>
<ol>
<li>Successful &ndash; Successfully viewed items. Have option to add to cart.</li>
<li>Unsuccessful &ndash; Failed to view items.</li>
<li>Exception &ndash; Stay in same page if possible.</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title: </strong>Add item in add cart</p>
<p>Actor: Register person&nbsp;&nbsp;</p>
<p>Scenario: Register customer can add items in Add cart. If a customer doesn't have an account, they need to registration first. Then the customer can items add form the views item to add cart.</p>
<p><strong>Exception: </strong></p>
<ol>
<li>No internet connection.</li>
<li>Database not found</li>
</ol>
<p><strong>Precondition:</strong></p>
<ol>
<li>Register person must be sign in.</li>
</ol>
<p><strong>Post-condition: </strong></p>
<ol>
<li>Stay in same page as possible</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong>&nbsp; Purchasing Items</p>
<p><strong>Actor:</strong>&nbsp; Register person&nbsp;&nbsp;</p>
<p><strong>Scenario:</strong> Register customer reviews items in Add cart. Register customer provides payment and shipping information. System validates payment information and responds with confirmation of order and provides order number that Customer can use to check on order status. Employees will send a confirmation of order details and tracking number in an email.&nbsp;</p>
<p><strong>Exception: </strong></p>
<ol>
<li>No internet connection.</li>
<li>Database not found</li>
</ol>
<p><strong>Precondition:</strong></p>
<ol>
<li>Register person must be sign in.</li>
</ol>
<p><strong>Post-condition: </strong></p>
<ol>
<li>Stay in same page as possible</li>
</ol>
<p><strong>&nbsp;</strong></p>
<table>
<tbody>
<tr>
<td width="623">
<p><strong>&nbsp;</strong></p>
</td>
</tr>
</tbody>
</table>
<p><strong>&nbsp;</strong></p>
<p><strong>Title</strong>: checkout verifying</p>
<p><strong>Actor:</strong> Employees, Super admin</p>
<p><strong>Scenario:</strong> For successful purchases, need to checkout verification. Super admin or employees can be done this verification. without verification purchases item be unsuccessful.</p>
<p><strong>Exception: </strong></p>
<ol>
<li>No internet connection.</li>
<li>Database not found</li>
</ol>
<p><strong>Precondition:</strong></p>
<ol>
<li>Employees and super admin must be sign in.</li>
</ol>
<p><strong>Post-condition: </strong></p>
<ol>
<li>Stay in Dashboard</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Item modification</p>
<p><strong>Actor:</strong> Employees, Super admin</p>
<p><strong>Scenario:</strong> Super admin or employees can be done item add, delete and edit. The owner who is the admin and has all access to the web application. With employees have the right to price increase/decrease.</p>
<p><strong>Exception: </strong></p>
<ol>
<li>No internet connection.</li>
<li>Database not found</li>
</ol>
<p><strong>Precondition: </strong></p>
<ol>
<li>Employees and super admin must be sign in.</li>
</ol>
<p><strong>Post-condition: </strong></p>
<ol>
<li>Stay in Dashboard</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Refund request&nbsp;</p>
<p><strong>Actor:</strong> Registered person&nbsp;</p>
<p><strong>Scenario:</strong> Customer ordered something, but product didn&rsquo;t meet his or her expectation. Or he didn&rsquo;t get the product. So, the customer wants a refund.&nbsp;</p>
<p><strong>Exception:</strong>&nbsp;</p>
<ol>
<li>Database not found</li>
<li>Customer did not buy any product.</li>
</ol>
<p><strong>Pre-condition:</strong></p>
<ol>
<li>Customers had to purchase something.&nbsp;</li>
<li>The customer has a valid right (meet the condition to claim refund) to claim a refund.&nbsp;</li>
</ol>
<p><strong>Post-condition:</strong>&nbsp;</p>
<ol>
<li>Successfully refund request proceed.&nbsp;</li>
<li>Couldn&rsquo;t proceed with a refund request.</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Refund request accept&nbsp;</p>
<p><strong>Actor:</strong>Employees&nbsp;</p>
<p><strong>Scenario:</strong> If a registered customer successfully requested for refund, authority has to accept it at first.&nbsp;</p>
<p><strong>Exception:</strong>&nbsp;</p>
<ol>
<li>No database connection.</li>
<li>Refund request doesn&rsquo;t meet refund policy.&nbsp;</li>
</ol>
<p><strong>Pre-condition:</strong>&nbsp;</p>
<ol>
<li>Customer has to have a valid reason to claim a refund.&nbsp;</li>
</ol>
<p><strong>Post-condition:&nbsp;</strong></p>
<ol>
<li>Refund request accepted.&nbsp;</li>
<li>request denied.&nbsp;</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Refund request confirmation</p>
<p><strong>Actor:</strong> Owner/ Super admin&nbsp;</p>
<p><strong>Scenario</strong>:</p>
<ol>
<li>Registered customer asked for a refund.&nbsp;</li>
<li>Employee already accepted the request.&nbsp;</li>
</ol>
<p><strong>Pre-condition:</strong>&nbsp;</p>
<ol>
<li>Refund request has to be confirmed by the employee.&nbsp;</li>
</ol>
<p><strong>Post-condition:</strong></p>
<ol>
<li>Successfully refund request confirmed.&nbsp;</li>
<li>Request denied.&nbsp;</li>
</ol>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="623">
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Title:</strong> Employee account&nbsp;</p>
<p><strong>Actor:</strong> Owner/ Super admin</p>
<p><strong>Scenario:</strong>&nbsp;</p>
<ol>
<li>Need to change any information about employees.&nbsp;</li>
<li>If an employee isn&rsquo;t working anymore, need to remove his/her account.&nbsp;</li>
</ol>
<p><strong>Exception:</strong></p>
<ol>
<li>That employee doesn&rsquo;t exist.&nbsp;</li>
</ol>
<p><strong>Pre-condition:</strong>&nbsp;</p>
<ol>
<li>There has to be an existing account for that employee.&nbsp;</li>
<li>Database not found.&nbsp;</li>
</ol>
<p><strong>Post-condition:</strong></p>
<ol>
<li>Change the information.</li>
<li>Deleted account.</li>
<li>Couldn&rsquo;t change information.&nbsp;</li>
<li>Couldn&rsquo;t delete the account.&nbsp;</li>
</ol>
<p>&nbsp;</p>
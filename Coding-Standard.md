<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Coding Standards Used</h1><h2>1. Airbnb JavaScript Style Guide</h2><h3>Purpose</h3><p>The NSU Companion project follows the commonly used Airbnb JavaScript coding conventions for writing clean, readable, and maintainable JavaScript and Node.js code.</p><p>These conventions are applied to the project's frontend and backend implementation.</p><h3>Key Rules</h3><ul><li><p>Use <code inline="">const</code> for variables that are not reassigned.</p></li><li><p>Use <code inline="">let</code> when reassignment is required.</p></li><li><p>Do not use <code inline="">var</code>.</p></li><li><p>Use <code inline="">camelCase</code> for variables and functions.</p></li><li><p>Use <code inline="">PascalCase</code> for React components.</p></li><li><p>Use meaningful names for variables, functions, and components.</p></li><li><p>Use arrow functions for callback functions and component-related operations where appropriate.</p></li><li><p>Use braces for conditional and function blocks.</p></li><li><p>Keep functions focused on a specific operation.</p></li><li><p>Use <code inline="">try...catch</code> for operations that may produce runtime errors.</p></li><li><p>Keep code consistently indented and formatted.</p></li><li><p>Use modular helper functions when the same operation is required in multiple places.</p></li></ul><h3>Example</h3><p>The project uses <code inline="">const</code> and arrow functions for frontend operations:</p><pre><code class="language-javascript">const updateStatus = (id, status) =&gt; {
  setOrders(
    orders.map((order) =&gt;
      order.id === id
        ? { ...order, status }
        : order
    )
  );
};
</code></pre><p>The code uses:</p><ul><li><p><code inline="">const</code></p></li><li><p>camelCase function naming</p></li><li><p>arrow functions</p></li><li><p>meaningful parameter names</p></li><li><p>clear conditional logic</p></li></ul><h3>Advantages</h3><ul><li><p>Makes JavaScript code easier to read.</p></li><li><p>Provides consistent naming across the project.</p></li><li><p>Makes frontend and backend code easier to maintain.</p></li><li><p>Helps different team members understand each other's code.</p></li><li><p>Improves code readability during testing and debugging.</p></li></ul><h3>Disadvantages</h3><ul><li><p>Developers need to consistently follow the conventions.</p></li><li><p>Inconsistent application of coding conventions can reduce readability.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>NSU Companion uses JavaScript, React, and Node.js. Therefore, Airbnb JavaScript conventions provide suitable guidelines for maintaining consistent JavaScript code across the frontend and backend.</p><hr><h2>2. Naming Convention</h2><h3>Purpose</h3><p>The project uses clear and descriptive naming conventions so that the purpose of variables, functions, and React components can be understood easily.</p><h3>Key Rules</h3><ul><li><p>Use <code inline="">camelCase</code> for variables.</p></li><li><p>Use <code inline="">camelCase</code> for functions.</p></li><li><p>Use <code inline="">camelCase</code> for event handlers.</p></li><li><p>Use <code inline="">PascalCase</code> for React components.</p></li><li><p>Use descriptive names instead of unclear abbreviations.</p></li><li><p>Function names should describe the operation they perform.</p></li></ul><h3>Examples</h3><p>Examples of function and variable naming used in the project include:</p><pre><code class="language-javascript">handleLogin()
handleLogout()
findUserByEmail()
findUserById()
createToken()
adminMiddleware()
updateStatus()
</code></pre><p>React components use PascalCase:</p><pre><code class="language-javascript">Dashboard
VendorManagement
StallManagement
OrdersPayments
</code></pre><p>These names make the purpose of the code easier to understand.</p><h3>Advantages</h3><ul><li><p>Improves readability.</p></li><li><p>Makes functions easier to identify.</p></li><li><p>Makes debugging easier.</p></li><li><p>Helps team members understand the code quickly.</p></li><li><p>Reduces ambiguity during development.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>The project contains multiple frontend and backend features. Descriptive naming allows developers to identify the purpose of functions and components without needing to inspect the entire implementation.</p><hr><h2>3. React Component Coding Standard</h2><h3>Purpose</h3><p>The frontend of NSU Companion is implemented using React. React component naming and JSX conventions are used to keep the user interface organized and understandable.</p><h3>Key Rules</h3><ul><li><p>Use <code inline="">PascalCase</code> for React component names.</p></li><li><p>Use descriptive names for components.</p></li><li><p>Use JSX to define the user interface.</p></li><li><p>Use <code inline="">camelCase</code> for event handlers.</p></li><li><p>Keep component-related functionality together.</p></li><li><p>Use meaningful state and property names.</p></li></ul><h3>Examples</h3><p>The Admin frontend contains components such as:</p><pre><code class="language-javascript">Dashboard
VendorManagement
StallManagement
OrdersPayments
</code></pre><p>The project also uses event handlers such as:</p><pre><code class="language-javascript">handleLogin()
handleLogout()
updateStatus()
</code></pre><h3>Advantages</h3><ul><li><p>Makes React components easy to identify.</p></li><li><p>Makes the frontend easier to maintain.</p></li><li><p>Improves readability of JSX code.</p></li><li><p>Helps developers understand the purpose of each interface section.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>NSU Companion contains an Admin frontend with different management functions. React component naming conventions make these different interface sections easier to identify and maintain.</p><hr><h2>4. Function Organization</h2><h3>Purpose</h3><p>Functions are organized according to the operation they perform. This helps separate different application tasks and makes the code easier to understand.</p><h3>Key Rules</h3><ul><li><p>Functions should have a clear purpose.</p></li><li><p>Function names should describe their operation.</p></li><li><p>Related operations should be grouped together.</p></li><li><p>Reusable operations should be implemented through helper functions.</p></li><li><p>Functions should avoid unnecessary complexity where possible.</p></li></ul><h3>Examples</h3><p>The backend uses helper functions such as:</p><pre><code class="language-javascript">findUserByEmail()
findUserById()
createToken()
publicUser()
</code></pre><p>Authentication-related operations are handled through functions such as:</p><pre><code class="language-javascript">handleLogin()
handleLogout()
</code></pre><p>The Admin frontend uses functions such as:</p><pre><code class="language-javascript">updateStatus()
</code></pre><p>for changing order status.</p><h3>Advantages</h3><ul><li><p>Makes code easier to understand.</p></li><li><p>Reduces unnecessary repetition.</p></li><li><p>Makes debugging easier.</p></li><li><p>Allows individual operations to be tested more easily.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>The project contains authentication, Admin management, orders, vendors, stalls, and other operations. Organizing these operations into clearly named functions makes the application easier to maintain.</p><hr><h2>5. Error Handling Standard</h2><h3>Purpose</h3><p>The backend uses error handling to prevent application failures and provide appropriate responses when an operation cannot be completed.</p><h3>Key Rules</h3><ul><li><p>Use <code inline="">try...catch</code> when an operation may produce an error.</p></li><li><p>Validate input before processing it.</p></li><li><p>Return meaningful error messages.</p></li><li><p>Use appropriate HTTP status codes.</p></li><li><p>Handle unsuccessful operations separately from successful operations.</p></li></ul><h3>Example</h3><pre><code class="language-javascript">try {
  const user = findUserByEmail(email);

  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  // Continue processing
} catch (error) {
  return res.status(500).json({
    message: "Server error"
  });
}
</code></pre><p>This allows the backend to handle errors without stopping the entire application.</p><h3>Advantages</h3><ul><li><p>Prevents unhandled runtime errors.</p></li><li><p>Makes API responses easier to understand.</p></li><li><p>Helps frontend developers identify failed requests.</p></li><li><p>Makes debugging easier.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>Authentication and Admin Management require reliable error handling because invalid credentials, unauthorized users, invalid requests, and missing resources must be handled properly.</p><hr><h2>6. HTTP API Response Standard</h2><h3>Purpose</h3><p>The backend uses HTTP status codes to communicate the result of API requests.</p><h3>Key Rules</h3><p>The project uses appropriate HTTP response codes according to the result of the request.</p><p>Examples include:</p><pre><code class="language-text">200 — Successful request
201 — Resource successfully created
400 — Invalid request or input
401 — Authentication required
403 — Access denied
404 — Resource not found
500 — Internal server error
</code></pre><h3>Example</h3><p>A successful operation can return:</p><pre><code class="language-javascript">return res.status(200).json({
  message: "Operation successful"
});
</code></pre><p>An unauthorized request can return:</p><pre><code class="language-javascript">return res.status(401).json({
  message: "Authentication required"
});
</code></pre><p>A request from a user without Admin permission can return:</p><pre><code class="language-javascript">return res.status(403).json({
  message: "Access denied"
});
</code></pre><h3>Advantages</h3><ul><li><p>Makes API behavior predictable.</p></li><li><p>Allows the frontend to identify request results.</p></li><li><p>Helps during backend testing.</p></li><li><p>Makes debugging API communication easier.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>The frontend communicates with the backend through API requests. Standard HTTP response codes allow the frontend to determine whether authentication, authorization, validation, or other operations succeeded or failed.</p><hr><h2>7. Authentication and Authorization Coding Standard</h2><h3>Purpose</h3><p>Authentication and authorization are implemented using separate checks to protect restricted Admin functionality.</p><h3>Key Rules</h3><ul><li><p>Authenticate users before accessing protected functionality.</p></li><li><p>Verify the user's identity.</p></li><li><p>Check the user's role before allowing Admin operations.</p></li><li><p>Return an appropriate response when authentication fails.</p></li><li><p>Return an appropriate response when authorization fails.</p></li><li><p>Keep authentication-related helper functions separate from general application operations.</p></li></ul><h3>Examples</h3><p>The backend contains authentication-related functions such as:</p><pre><code class="language-javascript">findUserByEmail()
findUserById()
createToken()
</code></pre><p>The project also uses Admin authorization through:</p><pre><code class="language-javascript">adminMiddleware()
</code></pre><p>This allows the system to distinguish between authenticated users and users who have permission to perform Admin operations.</p><h3>Advantages</h3><ul><li><p>Protects restricted Admin functionality.</p></li><li><p>Separates authentication from authorization.</p></li><li><p>Makes security-related logic easier to understand.</p></li><li><p>Allows authentication and authorization behavior to be tested independently.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>NSU Companion contains Admin Management functionality. Therefore, authentication and role-based authorization are necessary to ensure that only authorized users can access protected Admin operations.</p><hr><h2>8. Code Formatting and Readability</h2><h3>Purpose</h3><p>Consistent formatting is used throughout the project to make the source code easier to read and maintain.</p><h3>Key Rules</h3><ul><li><p>Use consistent indentation.</p></li><li><p>Use clear spacing around operators.</p></li><li><p>Use braces for multi-line blocks.</p></li><li><p>Format JSX so that nested elements are readable.</p></li><li><p>Keep related statements together.</p></li><li><p>Avoid unnecessarily complicated expressions.</p></li><li><p>Use readable line breaks for longer statements.</p></li></ul><h3>Example</h3><pre><code class="language-javascript">if (!response.ok) {
  throw new Error(
    data.message || "Failed to load vendors."
  );
}
</code></pre><p>This formatting makes the control flow and error handling easier to understand.</p><h3>Advantages</h3><ul><li><p>Improves readability.</p></li><li><p>Makes debugging easier.</p></li><li><p>Makes code review easier.</p></li><li><p>Helps team members work on the same codebase.</p></li></ul><hr><h2>9. Testing-Friendly Coding Practices</h2><h3>Purpose</h3><p>The backend and frontend functionality are written in a way that allows individual operations and API behaviors to be tested.</p><h3>Key Rules</h3><ul><li><p>Functions should have identifiable inputs and outputs.</p></li><li><p>API endpoints should return predictable HTTP status codes.</p></li><li><p>Authentication and authorization should produce testable results.</p></li><li><p>Invalid input should produce an expected error response.</p></li><li><p>Successful operations should produce an expected success response.</p></li><li><p>Different application behaviors should be testable using separate test cases.</p></li></ul><h3>Example</h3><p>Authentication behavior can be tested using different input conditions:</p><pre><code class="language-text">Valid authenticated Admin → Allow access
Authenticated non-Admin → 403 Forbidden
Unauthenticated request → 401 Unauthorized
</code></pre><p>Order status behavior can also be tested:</p><pre><code class="language-text">Pending → Valid
Preparing → Valid
Completed → Valid
Cancelled → Invalid
Empty status → Invalid
</code></pre><p>This structure makes it possible to test both successful and unsuccessful application behavior.</p><h3>Advantages</h3><ul><li><p>Makes backend testing easier.</p></li><li><p>Helps identify invalid input behavior.</p></li><li><p>Makes authentication and authorization easier to verify.</p></li><li><p>Makes API testing more systematic.</p></li></ul><h3>Why it is suitable for NSU Companion</h3><p>The project contains authentication, Admin Management, orders, vendors, and other backend functionality. These features require predictable behavior so that they can be tested using defined input conditions and expected results.</p><hr><h2>10. Overall Coding Standard</h2><p>The NSU Companion project follows the following coding standards:</p>
Coding Standard | Used
-- | --
const and let usage | ✓
Avoid var | ✓
camelCase naming | ✓
PascalCase React components | ✓
Meaningful variable names | ✓
Meaningful function names | ✓
Arrow functions | ✓
JSX conventions | ✓
Focused functions | ✓
Reusable helper functions | ✓
try...catch error handling | ✓
HTTP status codes | ✓
Authentication checks | ✓
Admin authorization | ✓
Consistent formatting | ✓
Testing-friendly API behavior | ✓

<h3>Conclusion</h3><p>The NSU Companion project uses consistent JavaScript, React, and Node.js coding practices to improve readability, maintainability, and reliability.</p><p>The main coding standards used are based on Airbnb JavaScript conventions, descriptive naming, React component conventions, organized functions, error handling, HTTP API response conventions, authentication and authorization practices, consistent formatting, and testable application behavior.</p><p>These standards are applied throughout the frontend and backend implementation to provide a consistent coding approach for the project.</p></body></html><!--EndFragment-->
</body>
</html>
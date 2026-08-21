<html>
<body>
<!--StartFragment--><html><head></head><body><h1>digital menu management — Unit Testing Documentation</h1><h2>1. Introduction</h2><p>This document describes the unit testing implementation for the <strong>NSU Companion Digital Menu Management System</strong>, covering both the frontend and backend applications.</p><p>The system consists of:</p><ul><li><p><strong>nsu-menu-frontend</strong> — React/Vite frontend application</p></li><li><p><strong>nsu-menu-backend</strong> — Express/Node.js backend application</p></li><li><p><strong>PostgreSQL + Prisma</strong> — database layer used by the backend</p></li><li><p><strong>Vitest</strong> — testing framework used for unit testing</p></li></ul><p>The objective of unit testing is to verify that individual functions work correctly and produce the expected results for valid, invalid, and edge-case inputs.</p><p>The tests are designed to test business logic independently from the user interface, HTTP server, and database wherever possible.</p><hr><h1>2. Testing Objectives</h1><p>The main objectives of unit testing are:</p><ol><li><p>Verify that menu-search functionality works correctly.</p></li><li><p>Verify that stall and category filtering works correctly.</p></li><li><p>Verify that multiple filters can be combined.</p></li><li><p>Verify that empty search results are handled correctly.</p></li><li><p>Verify that filter options are generated correctly.</p></li><li><p>Verify that backend menu-item validation accepts valid data.</p></li><li><p>Verify that required fields are correctly validated.</p></li><li><p>Verify that invalid prices and preparation times are rejected.</p></li><li><p>Verify that the availability field accepts only Boolean values.</p></li><li><p>Verify that partial updates are validated correctly.</p></li><li><p>Verify that invalid payload types are rejected.</p></li><li><p>Ensure that the core frontend and backend business logic can be tested without requiring a database or browser.</p></li></ol><hr><h1>3. Testing Technology</h1><h2>3.1 Vitest</h2><p>The project uses <strong>Vitest 1.6.0</strong> as the unit-testing framework.</p><p>Vitest provides:</p><ul><li><p>Test suites using <code inline="">describe()</code></p></li><li><p>Individual test cases using <code inline="">it()</code></p></li><li><p>Assertions using <code inline="">expect()</code></p></li><li><p>Fast JavaScript testing</p></li><li><p>ES module support</p></li><li><p>Compatibility with Vite-based projects</p></li></ul><p>Both projects contain the following test command:</p><pre><code class="language-bash">npm test
</code></pre><p>This executes:</p><pre><code class="language-bash">vitest run
</code></pre><hr><h1>4. Frontend Unit Testing</h1><h2>4.1 Frontend Project</h2><p>The frontend project is:</p><pre><code class="language-text">nsu-menu-frontend
</code></pre><p>It is built using:</p><ul><li><p>React 18</p></li><li><p>Vite</p></li><li><p>JavaScript</p></li><li><p>Vitest</p></li><li><p>Tailwind CSS</p></li></ul><p>The frontend unit-test file is:</p><pre><code class="language-text">src/utils/filterMenuItems.test.js
</code></pre><p>The corresponding implementation file is:</p><pre><code class="language-text">src/utils/filterMenuItems.js
</code></pre><hr><h1>5. Frontend Function Under Test</h1><p>The main function tested is:</p><pre><code class="language-javascript">filterMenuItems()
</code></pre><p>This function is responsible for filtering menu items according to:</p><ul><li><p>Search term</p></li><li><p>Stall</p></li><li><p>Category</p></li></ul><p>The function is deliberately implemented as pure JavaScript logic rather than React-specific code.</p><p>This makes it possible to test the function without:</p><ul><li><p>Rendering React components</p></li><li><p>Opening a browser</p></li><li><p>Starting the frontend server</p></li><li><p>Connecting to the backend</p></li><li><p>Connecting to PostgreSQL</p></li></ul><p>The frontend also contains:</p><pre><code class="language-javascript">getFilterOptions()
</code></pre><p>This function generates unique filter options for stall and category dropdowns.</p><hr><h1>6. Frontend Test Data</h1><p>The unit tests use four sample menu items:</p>
Item | Stall | Category
-- | -- | --
Chicken Tehari | Rongin Bhaat | Rice & Curry
Beef Kala Bhuna | Rongin Bhaat | Rice & Curry
Chicken Shawarma Roll | Grill Corner | Fast Food
Cold Coffee | Cafe Corner | Beverages

<p>The strongest current unit-test coverage is therefore around <strong>FR-2.4 filtering/search functionality</strong> and <strong>backend menu-item validation used by FR-2.1/FR-2.2</strong>.</p><hr><h1>25. Example Expected Successful Test Report</h1><p>After correctly installing the dependencies, the expected result is conceptually:</p><pre><code class="language-text">Test Files  2 passed
Tests       19 passed
</code></pre><p>The exact Vitest output formatting may differ depending on the installed Vitest version and operating system.</p><hr><h1>26. Important Note About the Uploaded Project</h1><p>I inspected the uploaded project and confirmed that the menu projects already contain:</p><pre><code class="language-text">nsu-menu-frontend/
└── src/
    └── utils/
        ├── filterMenuItems.js
        └── filterMenuItems.test.js
</code></pre><p>and:</p><pre><code class="language-text">nsu-menu-backend/
└── src/
    └── validation/
        ├── menuItem.js
        └── menuItem.test.js
</code></pre><p>Both projects also define:</p><pre><code class="language-bash">npm test
</code></pre><p>as the Vitest test command.</p><p>When I attempted to execute the tests from the uploaded archive, the bundled <code inline="">node_modules</code> environment was incomplete for the current Linux runtime because a Rollup optional dependency was missing. This is an environment/dependency issue, not evidence that the test cases themselves are failing.</p><p>On your Windows 11 machine, the recommended approach is to reinstall the dependencies rather than relying on the <code inline="">node_modules</code> directory contained in the ZIP:</p><pre><code class="language-bash">rmdir /s /q node_modules
del package-lock.json
npm install
npm test
</code></pre><p>If you are using PowerShell, use:</p><pre><code class="language-powershell">Remove-Item -Recurse -Force node_modules
Remove-Item package-lock.json
npm install
npm test
</code></pre><p>For the backend, the same dependency-cleanup approach can be used if Vitest produces a dependency error.</p><hr><h1>27. Conclusion</h1><p>The NSU Companion Menu Management system currently implements unit testing using Vitest for both the frontend and backend.</p><p>The frontend tests verify the correctness of:</p><pre><code class="language-text">filterMenuItems()
getFilterOptions()
</code></pre><p>while the backend tests verify:</p><pre><code class="language-text">validateMenuItemPayload()
</code></pre><p>There are currently <strong>19 menu-related unit test cases</strong>:</p><ul><li><p><strong>11 frontend tests</strong></p></li><li><p><strong>8 backend tests</strong></p></li></ul><p>The tests cover normal operation, invalid input, edge cases, filtering behavior, validation rules, and partial updates.</p><p>The current testing structure provides a strong foundation for the menu-management business logic. For complete automated testing of the application, the next step would be to add React component tests and backend API integration tests.</p></body></html><!--EndFragment-->
</body>
</html>
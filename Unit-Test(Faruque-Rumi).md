<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NSU Companion — Unit Testing</h1><h2>1. Unit Testing Overview</h2><p>Testing was performed for the <strong>Authentication</strong> and <strong>Admin Management</strong> features using frontend and backend automated tests.</p><h3>Testing Tools</h3><ul><li><p><strong>Frontend:</strong> Vitest + React Testing Library + jest-dom</p></li><li><p><strong>Backend:</strong> Vitest API/Integration Tests</p></li><li><p><strong>Test Runner:</strong> Python (<code inline="">test.py</code>)</p></li></ul><hr><h2>2. Frontend Tests</h2><h3>Authentication Frontend</h3><p>Test file:</p><p><code inline="">frontend-authentication/src/test/Authentication.test.jsx</code></p><p>The tests verify:</p><ul><li><p>Login page is displayed.</p></li><li><p>User can log in successfully.</p></li><li><p>Invalid login shows an error.</p></li><li><p>Admin users can access the Admin Panel link.</p></li><li><p>User logout works and removes login information.</p></li></ul><h3>Admin Management Frontend</h3><p>Test file:</p><p><code inline="">frontend-admin/src/test/AdminManagement.test.jsx</code></p><p>The tests verify:</p><ul><li><p>Admin Dashboard loads correctly.</p></li><li><p>Vendor Management displays vendors.</p></li><li><p>Vendors can be added.</p></li><li><p>Stall Management works.</p></li><li><p>Stalls can be added.</p></li><li><p>Vendor/stall status can be changed.</p></li><li><p>Orders are displayed and updated.</p></li><li><p>Admin configuration functions correctly.</p></li></ul><h3>Small Frontend Test Example</h3><pre><code class="language-javascript">it("shows the Admin Dashboard by default", async () =&gt; {
  render(&lt;App /&gt;);

  expect(
    await screen.findByRole("heading", {
      name: "Admin Dashboard",
    })
  ).toBeInTheDocument();
});
</code></pre><p>This test passes when the <strong>Admin Dashboard</strong> heading appears.</p><hr><h2>3. Backend API Tests</h2><p>Test file:</p><p><code inline="">backend/admin.api.test.js</code></p><p>The backend tests verify:</p><ul><li><p>Unauthenticated users receive <strong>401</strong>.</p></li><li><p>Students trying to access admin functions receive <strong>403</strong>.</p></li><li><p>Admin users can access the dashboard.</p></li><li><p>Dashboard statistics are returned.</p></li><li><p>Valid order statuses are accepted.</p></li><li><p>Invalid order statuses are rejected with <strong>400</strong>.</p></li><li><p>Nonexistent orders return <strong>404</strong>.</p></li><li><p>Vendors and stalls can be created.</p></li><li><p>Missing required vendor/stall data is rejected.</p></li><li><p>Admin resources such as vendors, stalls, orders and configuration can be retrieved.</p></li></ul><h3>Small Backend Test Example</h3><pre><code class="language-javascript">it("requires authentication", async () =&gt; {
  const result = await api("/api/admin/dashboard");

  expect(result.status).toBe(401);
});
</code></pre><p>This test verifies that an unauthenticated request is correctly rejected with <strong>HTTP 401 Unauthorized</strong>.</p><hr><h2>4. What <code inline="">test.py</code> Does</h2><p>The file:</p><p><code inline="">test.py</code></p><p>is the <strong>combined test runner</strong>. It does not contain the individual application tests.</p><p>It automatically:</p><ol><li><p>Starts the backend server on port <code inline="">5000</code>.</p></li><li><p>Waits for the backend to become available.</p></li><li><p>Runs the backend API tests.</p></li><li><p>Runs the Admin frontend tests.</p></li><li><p>Runs the Authentication frontend tests.</p></li><li><p>Stops the backend server.</p></li><li><p>Generates <code inline="">TEST_RESULT.md</code>.</p></li><li><p>Reports <strong>PASS</strong> only when all three test suites pass.</p></li></ol><p>The main commands executed by <code inline="">test.py</code> are:</p><pre><code class="language-bash">npm run test:run
</code></pre><p>for the backend, Admin frontend, and Authentication frontend.</p><hr><h2>5. Test Execution</h2><p>The three test suites can also be executed separately:</p><pre><code class="language-bash"># Backend
cd backend
npm run test:run

# Admin Frontend
cd frontend-admin
npm run test:run

# Authentication Frontend
cd frontend-authentication
npm run test:run
</code></pre><p>The combined runner can be executed with:</p><pre><code class="language-bash">python test.py
</code></pre><hr><h2>6. Test Result</h2><p>The project's recorded test execution shows:</p>
Test Suite | Result
-- | --
Backend API Tests | PASS
Admin Frontend Tests | PASS
Authentication Frontend Tests | PASS
Overall Result | PASS

<p>The recorded test result contains exit code <code inline="">0</code> for all three suites, therefore the overall test status is <strong>PASS</strong>.</p><hr><h2>7. Conclusion</h2><p>The NSU Companion project uses automated testing at both frontend and backend levels. Frontend tests verify React UI behavior and user interactions, while backend tests verify API responses, authentication, authorization, validation, and resource operations.</p><p>The <code inline="">test.py</code> script provides a single automated way to run all three test suites and generate the final test report.</p></body></html><!--EndFragment-->
</body>
</html>
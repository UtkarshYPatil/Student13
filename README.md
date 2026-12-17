# Student 13 - FSD-II Practical Exam

## Program 1 (E10): Servlet Filter for Login Authentication

Folder: `Student13_P1`

Create a servlet filter that protects a URL such as /dashboard. In doFilter(), check whether the user's HttpSession contains a logged-in username. If the user is authenticated, continue the request with FilterChain.doFilter(); otherwise, redirect to the login page. Demonstrate access both before and after login, and explain init(), doFilter() and destroy().

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H09): JSTL-Based Student Course Management Using MVC and MySQL

Folder: `Student13_P2`

Develop a Student Course Management application using Java, JDBC, MySQL, Servlet, JSP and the MVC pattern. Create suitable student/course tables and retrieve records through a DAO. A servlet acts as controller and passes the result collection to a JSP. Use JSTL c:forEach, c:if, c:choose/c:when/c:otherwise and c:out to render the records, show course/status categories and handle empty results. Include a course filter or search option and avoid scriptlets and SQL code in JSP.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.

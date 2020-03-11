<p align="center"><br /> </p>
<p align="center">&nbsp;</p>
<p align="center"><strong><span style="font-family: 'Times New Roman', serif;"><span style="font-size: x-large;">5. Testing</span></span></strong></p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>5.1 Test Strategies</strong></span></span></p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>5.1.1 Scope and overview </strong></span></span></p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Creating a new Application (Say Educhasers) that offers coaching services. The goal of this project is to empower India and empower underprivileged talented students.</span></span></p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>5.1.2 Test Approach</strong></span></span></p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>1. Unit Testing: </strong></span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Unit testing involves individually testing units of code separately to make sure that it works on its own, independent of the other units. Unit testing is essentially a set of a path, a test performed to examine the several different paths through the modules.</span></span></p>
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">We tested the admin code of Educhasers to make sure that it works on Its own, independent on other units.</span></span></p>
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">i) </span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Module Interface test: </strong></span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">As checking of the admin module and student login page is done, it is checked whether the information is properly flowing into the dashboard (Educhasers Database) and properly happen out of it or not.</span></span></p>
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">ii) </span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Local data structures: Admin Module, Student Login Module, Apply Now Module.</strong></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">These are tested to inquiry if the local data within the module is stored properly or not.</span></span></p>
<p align="justify">&nbsp;</p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">iii) </span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Boundary Conditions: </strong></span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">It is observed that much software often fails at boundary related conditions. That&rsquo;s why boundary related conditions are always tested to make safe that the program is properly working at its boundary conditions.</span></span></p>
<p align="justify">&nbsp;</p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">iv) </span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Independent Paths: </strong></span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Home Page and the student application page is checked to make sure that they all are independent paths are tested to see that they are properly executing their task and terminating at the end of the program.</span></span></p>
<p>&nbsp;</p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">v) </span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Error Handling Paths:</strong></span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> Admin Dashboard and the student dashboard along with the student&rsquo;s mock test preparations and the admin CURD anomalies. These are tested to review if errors are handled properly by them or not.</span></span></p>
<p>&nbsp;</p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>2. Integration Testing:</strong></span></span></p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">The testing of all the modules for Educhasers web software is done by taking 2 or more modules at a time and checking the working condition of the Software is done at the same time to ensure the quality of the software with Bug-free. </span></span></p>
<p>&nbsp;</p>
<p><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">It deals with the verification of the high and low-level software requirements specified in the Software Requirements Specification/Data and the Software Design Document. It also verifies a software system's coexistence with others and tests the interface between of the software application. In this type of testing, modules are first tested individually and then combined to make a system.</span></span></p>
<p align="justify"><br /> </p>

![int1](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/int1.png)

<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Figure 5.1.2.2(a) &ndash; Integration Testing</span></span></p>

![int2](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/int2.png)

<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Figure 5.1.2.2(b) &ndash; Integration Testing</span></span></p>
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>3. Regression Testing:</strong></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">As we followed manual regression testing for the testing of the Educhasers software.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Manual regression testing was performed at the end of each iteration of our software development. Regression testing fully relied on test cases written during the development phase. We regularly revised the test suite to delete obsolete or inefficient test cases. This helped to keep the regression test suite relatively stable (200 &ndash; 220 test cases) and avoid unnecessary sprawling.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">In the course of the project, one of the most frequently changed features was home page management. And regression testing revealed that related functionality suffered with each new adjustment. Another issue found was the crashed database during database connections for admin and student login pages.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>4. Smoke Testing:</strong></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;">We used this smoke testing a verification method that can ensure that the product is stable and 100% functional. In short, it&rsquo;s the easiest method available to test all the functionalities of Educhasers.</span></span></p>
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;">As soon we are done with the development phase of our software we started firstly checking whether the software is up to the requirements of the project or not after qualifying this phase then we started going into the Educhasers website to check the functionalities of each module whether they are working with the expected standards are not. </span></span></p> 
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;">This test is performed to Educhasers software to make sure that the build is stable enough to undergo regression and functional testing.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;">By validating this testing we came to know the stability of Educhasers and by this, we started improving the same for Educhasers.</span></span></p>

![smk](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/smk.png)

<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>5. System Testing:</strong></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">This system testing is basically a part of software testing.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">To test the Educhasers as a whole, requirements, and expectations should be clear and we need to understand the real-time usage of the application too.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Also, most used third-party tools, versions of OSes, flavors and architecture of OSes can affect the system&rsquo;s functionality, performance, security, recoverability or install ability.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Therefore, while testing the Educhasers a clear picture of how the application is going to be used and what kind of issues it can face in real-time can be helpful.</span></span></p>
<ol type="a">
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Functionality Testing: </strong></span></span></span><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">We tested Educhasers for the functionality of the product whether it is working as per the requirements defined, within the capabilities of the system. This testing fails for the Educhasers as the admin and the student dashboards functionalities failed to work as per the requirements and thus started developing some of the useful modules to endure that they start working according to the requirements specified.</span></span></p>
</li>
</ol>
<p align="justify"><br /> </p>
<ol start="2" type="a">
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Recoverability Testing: </strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">We did recovery testing to make sure how well the system recovers from various input errors and other failure situations. Educhasers failed to recover the data whenever the system fails means whenever the wrong data or input have been entered.</span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Interoperability Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure whether the system can operate well with third-party products or not. As Educhasers satisfies all conditions for this testing as Educhasers allows all third-party products to include in it as we did the same for the application form for the student enrollments and the subscribe page and also for the payment page hence Educhasers satisfies the condition.</span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Performance Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure the system&rsquo;s performance under the various conditions, in terms of performance characteristics. Educhasers Website failed to perform its functionalities in this testing. </span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Scalability Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure the system&rsquo;s scaling abilities in various terms like user scaling, geographic scaling, and resource scaling. Educhasers failed this scalability testing.</span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Reliability Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure the system can be operated for a longer duration without developing failures.</span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Regression Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure the system&rsquo;s stability as it passes through an integration of different subsystems and maintenance tasks.</span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Documentation Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure that the system&rsquo;s user guide and other help topics documents are correct and usable.</span></span></span></p>
</li>
<li>
<p align="justify"><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><strong>Security Testing:</strong></span></span></span><span style="color: #3a3a3a;"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> This testing is done to make sure that the system does not allow unauthorized access to data and resources.</span></span></span></p>
</li>
</ol>
<p align="justify"><br /> </p>
<p align="justify">&nbsp;</p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>5.2 Test Cases and Reports</strong></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>5.2.1 Test Cases</strong></span></span></p>
<ol>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>Usability Testing: </strong></span></span></p>
</li>
</ol>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Web page content should be correct without any spelling or grammatical errors</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">All fonts should be the same as per the requirements.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">All the text should be properly aligned.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<p align="justify"><br /> </p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">All the error messages should be correct without any spelling or grammatical errors and the error message should match with the field label.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Tooltip text should be there for every field.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">All the fields should be properly aligned.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Enough space should be provided between field labels, columns, rows, and error messages.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">All the buttons should be in a standard format and size.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">The home link should be there on every single page.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Disabled fields should be grayed out.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Check for broken links and images.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">A confirmation message should be displayed for any kind of update and delete operation.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Check the site on different resolutions (640 x 480, 600x800 etc.?)</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Check the end-user can run the system without frustration.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Check the tab should work properly.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">The scroll bar should appear only if required.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<p align="justify"><br /> </p>
<ol start="2">
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>Compatibility Testing:</strong></span></span></p>
</li>
</ol>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">-&gt; Test the website in different browsers (IE, Firefox, Chrome, Safari, Opera) and ensure the website is displaying properly.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">-&gt; Test the HTML version being used is compatible with appropriate browser versions.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">-&gt; Test the images display correctly in different browsers.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">-&gt; Test the fonts are usable in different browsers.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">-&gt; Test the javascript code is used in different browsers.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">-&gt; Test the Animated GIF across different browsers.</span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ol start="3">
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>Database Testing:</strong></span></span></p>
</li>
</ol>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the database name: The database name should match the specifications.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the Tables, columns, column types and defaults: All things should match with the specifications.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify whether the column allows a null or not.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the Primary and foreign keys of each table.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the Stored Procedure:</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test whether the Stored procedure is installed or not.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the Stored procedure name</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the parameter names, types and number of parameters.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test the parameters if they are required or not.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test the stored procedure by deleting some parameters</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test when the output is zero, the zero records should be affected.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test the stored procedure by writing simple<a href="https://www.guru99.com/sql.html"> SQL </a>queries.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test whether the stored procedure returns the values</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Test the stored procedure with sample input data.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the behavior of each flag in the table.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Verify the data gets properly saved into the database after each page submission.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ol start="4">
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong>Validation Testing </strong></span></span></p>
</li>
</ol>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Validation of the student login and admin login form </span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Validation for the database connectivity form </span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has passed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Validation for the Subscribe</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Validation of the Newsletter</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<ul>
<li>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Validation for the user privileges to access data from the database.</span></span></p>
</li>
</ul>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"><em>Educhasers project has failed the above test</em></span></span></p>
<p align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"><strong> 

<p align="justify">&nbsp;</p>
<p align="justify"><strong><span style="font-family: 'Times New Roman', serif;"><span style="font-size: large;"> 5.2.2 Reports</span></span></strong></p>

![tb1](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/tb1.png)

<p style="text-align: left;" align="justify"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;"> Table 5.2.2</span></span></p>
<p>&nbsp;</p>

![tb2](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/tb2.png)

<p align="left"><span style="font-family: 'Times New Roman', serif;"><span style="font-size: medium;">Table 5.2.2.1</span></span></p>

![tb3](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/tb3.png)

![tb4](https://github.com/ramithKS/Educhasers/blob/master/resources_wiki/tb4.png)

<p align="center"><span style="font-size: x-large;"><strong>Software Release Notes</strong></span></p>
<p align="center">&nbsp;</p>
<p align="center">&nbsp;</p>
<p><span style="font-size: medium;"><strong>Product/Project: Educhasers</strong></span></p>
<p><span style="font-size: medium;"><strong>Release Date: 07-03-2020</strong></span></p>
<p><span style="font-size: medium;"><strong>Description:</strong></span><span style="font-size: medium;"> This release includes a fix for the critical security vulnerability on admin, teacher, student and some minor feature improvements</span></p>
<p><span style="font-size: medium;"><strong>Fixes: </strong></span></p>
<ol>
<li>
<p><span style="font-size: medium;">Tried our best for fixing of data leakage issue in this page.</span></p>
</li>
<li>
<p><span style="font-size: medium;">Tried our best to give correct and valid Inputs and outputs</span></p>
</li>
<li>
<p><span style="font-size: medium;">Tried to give our best to validate negative inputs.</span></p>
</li>
</ol>
<p><span style="font-size: medium;"><strong>Improvements: </strong></span></p>
<ol>
<li>
<p><span style="font-size: medium;">Need to improve hashing of data in database.</span></p>
</li>
<li>
<p><span style="font-size: medium;">Need to improve Data Security</span></p>
</li>
<li>
<p><span style="font-size: medium;">Need to improve Integration of Data</span></p>
</li>
</ol>
<p>&nbsp;</p>
<p><span style="font-size: medium;"><strong>Known issues (if any):</strong></span></p>
<p><span style="font-size: medium;">Issue of taking Negative values for salary and some other properties in admin dashboard. </span></p>


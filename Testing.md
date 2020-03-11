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


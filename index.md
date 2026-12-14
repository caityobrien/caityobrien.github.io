---
layout: page
<!-- title: Caitlyn OBrien -->
<!-- feature_image: "20260806_203104.jpg" -->
---

<section class="hero">
   <span class="hero-eyebrow">Hello, I'm Caity</span>
   <h1>Software Developer &amp;<br>
      <span>Creative Problem Solver.</span>
   </h1>

   <p>Building thoughtful, user-centered solutions with intuitive design and efficient architecture.</p>

   <div class="hero-actions">
      <a href="#projects" class="btn-primary">Explore My Work</a>
      <a href="https://github.com/cobrien-snhu" class="btn-secondary">GitHub</a>
   </div>
</section>
   
## About<br/>
Hi, I'm Caitlyn O'Brien, a computer science student at Southern New Hampshire University with a passion for software development, problem-solving, and continuous learning. 

For me, software development is an opportunity to turn curiosity into something useful.

## Professional Self-Assessment

Throughout my academic journey, I've developed applications using Java, C++, and Python, worked with local and cloud-based databases, and explored game development using Unreal Engine and OpenGL.

My interests span mobile application development, game development, software architecture, and database management. I particularly enjoy finding the balance between efficient, maintainable code and thoughtful, intuitive user experiences. Previous to starting this degree, I had very little experience in programming or computers in general but what I did know is I love to build things and I can't help but solve a problem. 

The coursework exposed me to a variety of disciplines within computer science, helping me identify where my strengths and interests align. While I recognize the importance of cybersecurity, I discovered that my passion aligns more with software development and creative problem-solving. The skills I've acquired have already been helping me in my current employment since I work with code everyday and a system that is easier understood with a deep knowledge of how programs work.

Something I've been told is that I'm never satisfied with something simply *working*. I need to know how it works, whether it could work better, and how to make it more maintainable. I enjoy understanding how things work, identifying opportunities for improvement, and creating practical solutions.

For example, in my CS 210 Programming Languages class, we created an investment calculator for a fake banking app that would ask a user for the Initial Investment Amount, Monthly Deposit, Annual Interest, and Number of Years then output their Balance and Interest With Additional Monthly Deposits and Balance and Interest Without Additional Monthly Deposits. The requirements for this assignment were that it had to be formatted a specific way which included a header with a line of asterisks or dashes. Well, instead of figuring out how many characters were required for each header, I created two methods that would adjust with the length of the header titles.

```cpp
//prints with deposit header
void static printWDHeader() {
	const int t_charLimit = 62;
	int t_edgeChar;

	string t_header2 = "Balance and Interest With Additional Monthly Deposits";

	t_edgeChar = ((t_charLimit - t_header2.size()) / 2);
	cout << endl << endl;
	for (int i = 0; i < t_edgeChar; ++i) {
		cout << ' ';
	}
	cout << t_header2;
	for (int i = 0; i < t_edgeChar; ++i) {
		cout << ' ';
	}
	cout << endl;
	for (int i = 0; i < t_charLimit; ++i) {
		cout << '-';
	}
	cout << "\n" << "Year" << "\t  Year End Balance" << "\t  Year End Earned Interest" << "  " << endl;
	for (int i = 0; i < t_charLimit; ++i) {
		cout << '-';
	}
}

//prints without deposits header
void static printWODHeader() {
	const int t_charLimit = 62;
	int t_edgeChar;

	string t_header1 = "Balance and Interest Without Additional Monthly Deposits";

	t_edgeChar = ((t_charLimit - t_header1.size()) / 2);
	for (int i = 0; i < t_edgeChar; ++i) {
		cout << ' ';
	}
	cout << t_header1;
	for (int i = 0; i < t_edgeChar; ++i) {
		cout << ' ';
	}
	cout << endl;
	for (int i = 0; i < t_charLimit; ++i) {
		cout << '-';
	}
	cout << endl << "Year" << "\t  Year End Balance" << "\t  Year End Earned Interest" << "  " << endl;
	for (int i = 0; i < t_charLimit; ++i) {
		cout << '-';
	}
}
```
I've always preferred a creative problem-solving solution rather than admit defeat and fold my cards.

For example, during my very first CS class, Intro to Struct Databases DAD-220, I ran into a snag in week 4 and couldn't complete an assignment where I needed to import data from a .csv into tables. I had reached out to my professor and after a few emails back-and-forth, he was also unable to figure out why I was encountering these issues and said I could skip the import step and complete the rest of the assignment as much as I could. However, being the stubborn person I am and having a little bit of excel knowledge, I decided to write a formula that created the syntax required to "manually" import 38,159 records all at once:

<img src="/assets/images/DAD220_Example.png"
     alt="Example from DAD 220 class"
     width="600">
	 
I've had the privilege of serving a team as their lead in one of my game development electives. I learned the importance of coordinating efforts, maintaining clear communication, and ensuring individual contributions worked together toward a shared goal. This taught me that successful software development requires not only technical knowledge but also adaptability, collaboration, and balancing different ideas and approaches.

As the team lead, I approached task delegation by first identifying each team member's strengths, interests, and areas of expertise. Each week, I compiled a list of development tasks and encouraged team members to select responsibilities that aligned with their abilities and preferences. This approach promoted individual accountability while ensuring that the workload was distributed fairly.

At the end of each week, our team documented individual contributions for our professor to review and assess. To maintain transparency and ensure accurate representation, I asked each team member to document only their own contributions. If someone had not completed their documentation by Sunday evening, I recorded any contributions I could personally verify to ensure their work was appropriately recognized.

This experience strengthened my leadership, organizational, and communication skills while teaching me the importance of fostering an equitable and collaborative development environment.

My capstone project, Shelfy, reflects my growth as a developer and my ability to transform an existing application into a more scalable, secure, and user-centered product. The three enhancements presented in this portfolio demonstrate complimentary areas of computer science: software design and engineering, algorithms and data structures, and database management.

Together, these enhancements demonstrate my ability to design maintainable software architecture, evaluate algorithmic trade-offs, implement efficient data management solutions, and incorporate security throughout the development process.

## Projects<br/>
<div class="project-card">
   <div class="project-info">
      <span class="section-eyebrow">Featured Capstone Project</span>
      <h3>Shelfy</h3>
      <span class="project-subtitle">Inventory Management Application</span>
      <p>Shelfy is an inventory app I started in my CS 360 Mobile Architect and Programming class at SNHU.<br>
         I was inspired to create it to help my mom with her soap-making business. The app is meant to be used by hobbyists or small businesses to easily keep track of their inventory or collection in a cozy interface meant to provide a sense of comfort to the user.</p>
         <div class="tech-stack">
            <span class="tech-tag">Java</span>
            <span class="tech-tag">Android</span>
            <span class="tech-tag">Firebase</span>
            <span class="tech-tag">Room</span>
            <span class="tech-tag">MVVM</span>
         </div>
         <a href="/shelfy/" class="btn-primary">Explore Shelfy -></a>
   </div>
   <div class="project-preview">
      <img src="/assets/images/shelfy-home.png"
           alt="Shelfy application interface">
   </div>
</div>

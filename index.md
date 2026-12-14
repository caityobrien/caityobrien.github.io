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

I enjoy understanding how things work, identifying opportunities for improvement, and creating practical solutions. 

My interests span mobile application development, game development, software architecture, and database management. I particularly enjoy finding the balance between efficient, maintainable code and thoughtful, intuitive user experiences.

For me, software development is an opportunity to turn curiosity into something useful.

## Professional Self-Assessment

Throughout my academic journey, I've developed applications using Java, C++, and Python, worked with local and cloud-based databases, and explored game development using Unreal Engine and OpenGL. 

Something I've been told is that I'm never satisfied with something simply *working*. I need to know how it works, whether it could work better, and how to make it more maintainable. 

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

My capstone project, Shelfy, reflects my growth as a developer and my ability to transform an existing application into a more scalable, secure, and user-centered product.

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

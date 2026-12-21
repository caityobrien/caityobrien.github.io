---
layout: page
title: Shelfy
permalink: /shelfy/
article_class: wide-article
---

<div class="project-toc">
  <span class="section-eyebrow">Capstone Project Contents</span>
  <nav class="toc-grid" aria-label="Capstone Contents">
    <a href="#about-shelfy">About Shelfy -></a>
    <a href="#shelfy-the-original">Shelfy: The Original -></a>
    <a href="#shelfy-code-review-video">Shelfy Code Review Video -></a>
    <a href="#enhancement-one">Enhancement One -></a>
    <a href="#enhancement-two">Enhancement Two -></a>
    <a href="#enhancement-three">Enhancement Three -></a>
<a href="#additional-improvements">Additional Improvements -></a>
  </nav>
</div>

## About Shelfy

Shelfy is a cozy, cabin-inspired Android app for keeping track of an inventory of items, from an enthusiast's collection to craft supplies to tools in the garage or materials for a DIY build. Shelfy started as a project in my Mobile Architect and Programming class and grew into my capstone project, where I rebuilt it with professional architecture, faster search, and offline support.

**Highlights**

  - **Works offline:** a local SQLite database (Room) syncs with the cloud in pages, so your inventory is always available, even with no signal
  - **Instant search:** a radix trie with debounced input finds items by any word in their name, no matter how large the inventory grows
  - **Clean architecture:** MVVM with a repository layer, so every screen is testable and all cloud access goes through one place
  - **Built for security:** per-user access, validated data, and enforced limits in Firestore security rules, plus local data wiped on sign-out
  - **Your inventory, your way:** custom attributes like price, expiration date, color, and more
  - **Features:** generate QR codes for fast look-up and editing, low-stock alerts to keep you informed, a dashboard on the home-page to keep you updated when changes happen

**Built with:** Java - Android (MVVM, LiveData, Room) - Firebase Authentication & Cloud Firestore - JUnit

**What's next:** I'm preparing Shelfy for release on the Google Play Store.

### A Look Inside Shelfy

{% include screenshot-gallery.html images=site.data.shelfy_screenshots %}

## Shelfy: The Original

{% include artifact-panel.html url="https://github.com/caityobrien/Shelfy/tree/original-artifact" %}
<br/>
## Shelfy Code Review Video
{% include video-player.html video_id="FE8pGj7zcKc" title="2026 Capstone Project Code Review" %}
[Watch on YouTube](https://youtu.be/FE8pGj7zcKc)
<br/>
<!-- Enhancement One -->
<section class="enhancement" id="enhancement-one">
  <div class="enhancement-header">
    <span class="enhancement-number">01</span>
    <div>
      <span class="section-eyebrow">Enhancement One</span>
      <h2>Software Design and Engineering</h2>
    </div>
  </div>
  <div class="enhancement-content" markdown="1">

### Narrative
    
My main goal for the first enhancement was to implement an MVVM architecture where only one class would have access to the remote database, in this case, Firestore, which helps maintain a single source of truth for the entire flow of data.

I was woefully unprepared for how much work this was going to be and therefore needed to push the custom attributes "to the next sprint" (enhancement two). I did get some initial Firestore rules set up in this enhancement though, which was something I originally planned in Enhancement Three. Specifically, the rules would check that the user ID associated with the request to create, read, or write was the same userId assigned to that resource.

#### Architecture

  - MVVM refactor of every screen: Fragments -> ViewModels -> Repositories -> data sources
    
    Original Architecture:
    
    <img src="/assets/images/OriginalArchitecture.png"
         alt="Shelfy's original architecture"
         width="600">

    Planned Architecture:
    
    <img src="/assets/images/PlannedArchitecture.png"
         alt="The planned architecture"
         width="600">
  
  - RemoteDataSource as the only class that talks to Firebase (confirmed with git grep)
  
    <img src="/assets/images/git_grep.png"
         alt="Ran git grep to confirm only one file contacts the cloud"
         width="600">
  
  - Singleton repositories (Inventory, User, Auth) with shared LiveData
  - DataCallback interface and ReauthRequiredException, so Firebase types never leave the data layer

#### Custom Attributes

*Planned for Enhancement One, pushed to Enhancement Two*

  - 14 built-in attributes, with a max of 10 per item
  - Wheel picker (NumberPicker) to choose an attribute
  - Typed inputs: number keypad for numbers, date picker for dates
  - AttributeValidator: checks types, length, count, and unknown keys, with unit tests

### Course outcomes

These enhancements demonstrated my ability to implement a cleaner, more structured codebase that would ensure a single source of truth. Additionally, I was able to show I could prioritize work when met with a deadline I was unable to meet and address that concern honestly with leadership (my professor).

**Course outcomes 1 and 5 were my strongest in this enhancement:**

**Course Outcome 1:**

> Employ strategies for building collaborative environments that enable diverse audiences to support organizational decision-making in the field of computer science.

I met this outcome by implementing an architecture that supports a collaborative development environment (can work on UI, logic, and data independently), the Firebase gateway gives reviewers one place to audit data access, and the feature branches, tags, and step-by-step commits provide a clear history.

**Course Outcome 5:**

> Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.

This was met because I started Firestore rules early with the UID check and enforced attribute limits in the UI, ViewModel, and server, thus practicing defense in depth.
    
  Firestore Rules:<br>
  
  <img src="/assets/images/EnhancementOne_FirestoreRules.png"
       alt="Firestore Rules in Enhancement One"
       width="600">
    
  </div>
{% include artifact-panel.html url="https://github.com/caityobrien/Shelfy/tree/enhancement-one" %}
</section>
<br/>

<!-- Enhancement Two -->
<section class="enhancement" id="enhancement-two">
  <div class="enhancement-header">
    <span class="enhancement-number">02</span>
    <div>
      <span class="section-eyebrow">Enhancement Two</span>
      <h2>Algorithms and Data Structures</h2>
    </div>
  </div>
  <div class="enhancement-content" markdown="1">

### Narrative

The first goal for this enhancement was to implement a Radix Trie for the search functionality in the inventory screen to make searching less expensive since the list would sort and re-sort with every keystroke. The second goal was to set up a DiffUtil / ListAdapter for the RecyclerView. Half of this was done in the first enhancement since I had to move the code for the filters from the InventoryFragment to the InventoryAdapter while restructuring as part of the MVVM work. The rest was completed after the RadixTrie implementation was finished and tested.

I completed the custom attributes from the last enhancement. The user will be able to pick predefined custom attributes per item. I currently only have 14 options, but I plan on expanding that. As part of my unplanned work, I updated the UI colors and restructured the inventory_activity.xml and row_item.xml to look more friendly. I also wrote JUnit tests to validate the RadixTrie implementation. Although testing was not explicitly included in my enhancement plan, it was essential to the success of this enhancement.

#### Improve Inventory Search

  - Implemented Radix Trie search: The list would tear down and rebuild with every keystroke which cost O(n x m). The radix trie with edge splitting and the debounced search changed that to O(k + r)
  - Multi-word search: using set intersection ("claw ham")

#### Improve List Building

  - Added ListAdapter + DiffUtil: replaced "notifyDataSetChanged()" so only the rows that changed were updated
  - Moved filtering into the ViewModel with MediatorLiveData (search + low stock + sort)
  - Comparator-based sorts with undated items placed last
  - Added JUnit tests for trie search and attribute validator, including split and boundary cases

### Course outcomes

This enhancement helped demonstrate my ability to have a data mindset by effectively implementing methods that lower computing costs, reduce unnecessary data usage, and apply good practices that will deliver a good user experience.

**Course outcomes 2 and 3 were my strongest in this enhancement:**

**Course Outcome 2:**

> Design, develop, and deliver professional-quality oral, written, and visual communications that are coherent, technically sound, and appropriately adapted to specific audiences and contexts.

I explained the complexity of this functionality for both audiences: using Big-O terms for developers and "search stays fast as inventory grows" for everyone else. Additionally, I used the unit tests and clear before-and-after comparisons in the narrative and code review as evidence.

**Course Outcome 3:**

> Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution while managing the trade-offs involved in design choices.

I met these course outcomes because I was able to identify design alternatives and their trade-offs. I chose the Radix Trie over the standard trie (memory) and a sorted array (speed). I accepted the prefix-matching and rebuild-on-change as deliberate trade-offs. The search improved from O(n x m) to O(k + r) with debounce reducing how often it runs.
    
  </div>
{% include artifact-panel.html url="https://github.com/caityobrien/Shelfy/tree/enhancement-two" %}
</section>
<br/>

<!-- Enhancement Three -->
<section class="enhancement" id="enhancement-three">
  <div class="enhancement-header">
    <span class="enhancement-number">03</span>
    <div>
      <span class="section-eyebrow">Enhancement Three</span>
      <h2>Databases</h2>
    </div>
  </div>
  <div class="enhancement-content" markdown="1">

### Narrative

The first and most time-consuming goal was to implement a local database to accommodate users making changes while offline. I am fully aware that Firestore’s SDK already queues writes made offline, but if the app was terminated before connection is restored, those changes could be lost. Additionally, having this done in the app rather than depending on Firestore ensures that the data persists since Firestore’s cache can be cleared. The app will also control the sync, conflict resolution, and the local data source rather than relying on whatever Firestore's cache does. The other goal for this enhancement was extra security rules in Firestore, composite indexes, and server-side pagination.
    
#### SQLite / Room

  - Added Room (SQLite) local database: entity, DAO, TypeConverter (map <-> JSON), local database class
  - Offline support: the screens read from Room, so items show without internet
  - Local-first saves: add and edit work offline, and Firestore updates later
  - Per-user local data: switchMap on the signed-in user
  - Paged-incremental sync: limit + startAfter cursor, replacing the real-time listener
  - Composite index: userId + lastModified
  - Soft deletes so deletions sync to other devices
  - "@Transaction" for applying sync pages
  - Firestore rules: get/list split, enforced page limit of 50, field validation (types, ranges, lengths), custom attribute allowList, and null-tolerant optional fields

### Course Outcomes

This enhancement demonstrated my ability to add features that enhance user experience while ensuring data is still secure.

**Course outcomes 4 and 5 were my strongest in this enhancement:**

**Course Outcome 4:**

> Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.

I met this outcome through the techniques and tools used to complete the enhancement, including Room/SQLite with a DAO, TypeConverters, indexes, and transactions. I implemented offline-first synchronization using cursor pagination, a composite index, and soft deletes. I also used the Firebase Console, Logcat, and airplane mode testing to validate the implementation.

**Course Outcome 5:**

> Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.

This was met by Firestore rules like owner-only access, a get/list split, an enforced page limit of 50, field validation, and the attribute allowlist. Checking Logcat helped narrow down a typo I had in the rules and a rule that blocked an ownerless write.
    
  </div>
{% include artifact-panel.html url="https://github.com/caityobrien/Shelfy/tree/enhancement-three" %}
</section>

<section class="enhancement" id="additional-improvements" markdown="1">
  
## Additional Improvements

Development continued beyond the three planned capstone enhancements. The tagged versions preserve the application at each enhancement milestone, while the latest version incorporates additional functionality, usability improvements, and bug fixes made throughout the development process.

**Login and accounts**
  - Stay signed in: reopening the app skips login, even offline (win for Guests)
  - LoginViewModel handles sign-in, sign-up, guest login, loading state, and errors
  - Sign out that clears the back stack
  - Guest sign-out warning: guest items can't be recovered
  - Data cleanup on sign-out: repositories reset and the local database is wiped

**Screens and behavior**
  - HomeViewModel for the dashboard (MediatorLiveData for counts, Transformation.map for the welcome name)
  - Low-stock alerts as local notifications, replacing SMS requirement from the original assignment rubric
  - Snackbar feedback throughout the app, styled in the theme, replacing all Toasts
  - QR Scanner permissions: asks once, no repeated dialogs, plus a Snackbar with a Settings shortcut
  - QR code sharing fix: read permissions granted to the receiving app
  - Forced light mode (for now), bottom nav height fix, UI polish

**Profile and notifications**
  - Change email with a verification link and password re-authentication
  - Guest settings persist
  - Data minimization: removed the SEND_SMS permission and stopped collecting phone numbers
  - Sensitive changes require a recent sign-in, and email changes must be verified before they take effect
  - Friendly auth errors: users never see raw Firebase error messages
  
  {% include artifact-panel.html url="https://github.com/caityobrien/Shelfy/tree/enhancedVersion" %}
</section>

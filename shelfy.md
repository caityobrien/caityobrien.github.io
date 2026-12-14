---
layout: page
title: Shelfy
permalink: /shelfy/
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

{% include artifact-panel.html url="https://github.com/cobrien-snhu/Shelfy/tree/original-artifact" %}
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

### Initial Plan:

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
  - DataCallback interface and ReauthRequiredException, so Firebase types never leaves the data layer

#### Custom Attributes

*Planned for Enhancement One, pushed to Enhancement Two*

  - 14 built-in attributes, with a max of 10 per item
  - Wheel picker (NumberPicker) to choose an attribute
  - Typed inputs: number keypad for numbers, date picker for dates
  - AttributeValidator: checks types, length, count, and unknown keys, with unit tests
    
  </div>
{% include artifact-panel.html url="https://github.com/cobrien-snhu/Shelfy/tree/enhancement-one" %}
</section>
<br/>
<!-- Enhancement Two -->
<section class="enhancement" id="enhancement-two">
  <div class="enhancement-header">
    <span class="enhancement-number">02</span>
    <div>
      <span class="section-eyebrow">Enhancement Two</span>
      <h2>Algorithms and Data Structure</h2>
    </div>
  </div>
  <div class="enhancement-content" markdown="2">
    <!-- narrative goes here -->
  </div>
{% include artifact-panel.html url="https://github.com/cobrien-snhu/Shelfy/tree/enhancement-two" %}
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
  <div class="enhancement-content" markdown="3">
    <!-- narrative goes here -->
  </div>
{% include artifact-panel.html url="https://github.com/cobrien-snhu/Shelfy/tree/enhancement-three" %}

## Other work completed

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
</section>

<html><body>
<!--StartFragment--><html><head></head><body><h1>Project Requirements Wiki</h1>
<blockquote>
<p>A centralized platform to help users track viewing progress, manage watchlists, and find where to watch their favorite content.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#overview">Overview</a></li>
<li><a href="#user-scenario">User Scenario</a></li>
<li><a href="#business-requirement">Business Requirement</a></li>
<li><a href="#use-cases--functional-requirements">Use Cases &amp; Functional Requirements</a></li>
<li><a href="#non-functional-requirements">Non-Functional Requirements</a></li>
</ul>
<hr>
<h1>Overview</h1>
<h2>User Scenario</h2>
<blockquote>
<p><em>A Day in the Life of Lucas</em></p>
</blockquote>
<p><strong>Morning</strong>
Lucas scrolls through his streaming service, trying to remember which episode of his favorite series he watched last. <em>"Was I on episode 5 or 6?"</em> he wonders, annoyed at having to skim through scenes to jog his memory.</p>
<p><strong>Late Morning</strong>
While chatting with a coworker, Lucas hears about a new movie that sounds interesting. <em>"You have to watch it!"</em> they say, but by the time Lucas gets home, he's forgotten the title. <em>"I should write these down somewhere,"</em> he mutters.</p>
<p><strong>Lunch</strong>
Lucas realizes he's spent hours scrolling through streaming platforms recently, looking for something to watch. <em>"If I had a list of shows and movies I want to see, this wouldn't happen,"</em> he thinks.</p>
<p><strong>Afternoon</strong>
Lucas browses social media and sees recommendations for several shows with great reviews. He feels overwhelmed by all the options and wonders how to prioritize what to watch next.</p>
<p><strong>Evening</strong>
As Lucas winds down, he reflects on how much he loves discovering new content but wishes he had a way to stay organized. <em>"If I could track what I've watched, what I want to watch, and where to find it, my evenings would be so much better,"</em> he resolves.</p>
<hr>

## Business Requirement

The system must provide a centralized platform that allows users to track viewing progress, save and prioritize content recommendations, and identify where to watch them — eliminating the disorganization that leads to lost progress, forgotten titles, and wasted time browsing.

---

## Use Cases & Functional Requirements

### UC-1 — Track Viewing Progress

**Description:** Lucas needs to log which episode and season he's currently on for any series he's watching, so he never loses his place.

| ID | Functional Requirement |
|----|------------------------|
| [FR-1.1](https://github.com/djtarulis/cs690devops/issues/2) | Users can mark a title as **Watched**, **Watching**, or **Want to Watch** |
| [FR-1.2](https://github.com/djtarulis/cs690devops/issues/3) | For series, users can log the specific season and episode they are currently on |
| [FR-1.3](https://github.com/djtarulis/cs690devops/issues/4) | Users can view a complete history of all content they have finished |

---

### UC-2 — Save Content for Later (Watchlist)

**Description:** When Lucas hears about a movie or show from a coworker, social media, or any other source, he needs a quick way to capture it before he forgets.

| ID | Functional Requirement |
|----|------------------------|
| [FR-2.1](https://github.com/djtarulis/cs690devops/issues/5) | Users can add a title to their watchlist manually by typing a name |
| [FR-2.2](https://github.com/djtarulis/cs690devops/issues/6) | Users can attach a note or source when saving a title (e.g., *"Recommended by coworker"*) |
| [FR-2.3](https://github.com/djtarulis/cs690devops/issues/7) | Users can remove or archive titles from their watchlist |
| [FR-2.4](https://github.com/djtarulis/cs690devops/issues/8) | Users can prioritize or reorder items in their watchlist |

---

### UC-3 — Browse a Personal Watchlist

**Description:** Instead of scrolling endlessly through streaming platforms, Lucas should be able to consult his own curated list of content he actually wants to watch.

| ID | Functional Requirement |
|----|------------------------|
| [FR-3.1](https://github.com/djtarulis/cs690devops/issues/9) | Users can filter and sort their watchlist by genre, priority, or date added |
| [FR-3.2](https://github.com/djtarulis/cs690devops/issues/10) | Users can tag or categorize titles (e.g., *Movies*, *Comedy*, *Watch with Partner*) |

---

### UC-4 — Prioritize Content

**Description:** When overwhelmed by options, Lucas needs a way to rank or organize what he wants to watch next so decision fatigue doesn't paralyze him.

| ID | Functional Requirement |
|----|------------------------|
| [FR-4.1](https://github.com/djtarulis/cs690devops/issues/11) | Users can assign a priority level (e.g., High / Medium / Low) to any watchlist item |
| [FR-4.2](https://github.com/djtarulis/cs690devops/issues/12) | Users can sort their watchlist by priority to surface the most important titles first |
| [FR-4.3](https://github.com/djtarulis/cs690devops/issues/13) | The system can suggest what to watch next based on the user's highest-priority unwatched titles |

---

### UC-5 — Know Where to Watch

**Description:** Lucas needs to know which streaming platform carries each title so he isn't hunting across services.

| ID | Functional Requirement |
|----|------------------------|
| [FR-5.1](https://github.com/djtarulis/cs690devops/issues/14) | Each title displays which streaming platform(s) it is currently available on |
| [FR-5.2](https://github.com/djtarulis/cs690devops/issues/15) | Platform availability information is refreshed regularly to reflect current catalog changes |
| [FR-5.3](https://github.com/djtarulis/cs690devops/issues/16) | Users are notified if a saved title becomes available on a platform they have access to |

---

### UC-6 — Quick Capture

**Description:** Lucas needs to be able to save a title instantly, in the moment, with minimal friction — whether he's on his phone between meetings or browsing social media late at night.

| ID | Functional Requirement |
|----|------------------------|
| [FR-6.1](https://github.com/djtarulis/cs690devops/issues/17) | Users can add a title with only a name and nothing else required |
| [FR-6.2](https://github.com/djtarulis/cs690devops/issues/18) | The system provides search autocomplete to resolve partial or misspelled title entries |

---

## Non-Functional Requirements

### Usability

| ID | Requirement |
|----|-------------|
| [NFR-1.1](https://github.com/djtarulis/cs690devops/issues/19) | A user must be able to add a title to their watchlist in under 10 seconds with no prior training |
| [NFR-1.2](https://github.com/djtarulis/cs690devops/issues/20) | The system must be fully accessible on both mobile and desktop devices |

---

### Performance

| ID | Requirement |
|----|-------------|
| [NFR-2.1](https://github.com/djtarulis/cs690devops/issues/21) | Search and autocomplete results must return within 2 seconds |
| [NFR-2.2](https://github.com/djtarulis/cs690devops/issues/22) | Watchlist and progress data must load within 3 seconds on a standard mobile connection |

---

### Reliability

| ID | Requirement |
|----|-------------|
| [NFR-3.1](https://github.com/djtarulis/cs690devops/issues/23) | The system must persist all user data reliably — no viewing progress or watchlist entries should ever be silently lost |
| [NFR-3.2](https://github.com/djtarulis/cs690devops/issues/24) | Platform availability data must be refreshed on a regular schedule to prevent stale results |

---

### Scalability

| ID | Requirement |
|----|-------------|
| [NFR-4.1](https://github.com/djtarulis/cs690devops/issues/25) | The system must support watchlists of unlimited size without degrading performance |
| [NFR-4.2](https://github.com/djtarulis/cs690devops/issues/26) | The system must accommodate a growing number of supported streaming platforms without architectural rework |

---

### Privacy & Security

| ID | Requirement |
|----|-------------|
| [NFR-5.1](https://github.com/djtarulis/cs690devops/issues/27) | User watchlist and viewing history data must be stored securely |
| [NFR-5.2](https://github.com/djtarulis/cs690devops/issues/28) | User data must never be shared with third parties without explicit user consent |

---

### Maintainability

| ID | Requirement |
|----|-------------|
| [NFR-6.1](https://github.com/djtarulis/cs690devops/issues/29) | Streaming platform integrations must be modular so that new services can be added without significant rework |
| [NFR-6.2](https://github.com/djtarulis/cs690devops/issues/30) | The codebase must include documentation sufficient for a new developer to onboard within one day |

---
## 6.5.1 Metrics
* Task success rate: Measures the percentage of users who complete a task without help. It helps you understand if users can intuitively complete key tasks on your mobile site or app.
* Time on task: Measures how much time a user takes to complete a specific task. This metric is especially useful because longer times uncover potential user friction or confusion.
* Tap accuracy: Measures how often users tap an element correctly on their first try. Use it to evaluate your mobile site or app’s tap targets, navigability, and overall ease-of-use when it comes to gestures.
* Abandonment rates: This KPI tells you when users drop off in a testing session. It helps you pinpoint friction in your mobile flows where users are having the most trouble.
* Enjoyment: The enjoyment can be measure through a Likert scale. It helps quantify the enjoyment of the user while using your app. This gives insight in the user experience of the app and how we can improve our UI and interactions.

## 6.5.2 Tools
* Maze: Maze is a leading user research platform that offers [Mobile Usability Testing](https://maze.co/features/mobile-testing/) to help you create better, more cohesive mobile experiences. With Maze’s desktop and mobile testing platforms, your usability testing is fully native, giving you detailed recordings and mobile journey tracking. Combined with rich, quantitative metrics such as success rates, user paths, and heatmaps, Maze gives you authentic user insights in a fully mobile context. Plus, Maze also offers automated, AI-powered reports, making it easy to share your insights with stakeholders for swift, data-backed decision making.

* Loop 11: Loop 11 is a UX research tool with advanced filtering and analysis capabilities. Besides offering a range of moderated and unmoderated mobile usability tests, such as A/B testing, Loop 11 also specializes in creating deep AI-assisted summaries alongside a range of flexible audio and screen recordings.

* Playbook UX: Playbook UX is a user research platform that makes it especially easy to assign usability tasks and have participants record them live. While it comes with plenty of methods to choose from, Playbook UX is especially known for its flexible usability tests for mobile applications, websites, prototypes, concepts, and more. Users can quickly gather feedback in the form of videos and AI-assisted analytics reports with task completion and user flows.

* UXtweak: UXtweak comes with a range of mobile testing options for Figma prototypes, beta versions on TestFlight, APK download links, Google Play, and App Store apps. It also offers a range of customization features, such as a rich text editor and follow-up questions for greater control over usability tests.

* Userlytics: Userlytics is another research platform that helps you get both qualitative and quantitative data through mobile user research methods. Besides recording participants’ facial expressions during usability tests, Userlytics also offers a range of methods like A/B testing, preference tests, 5-second tests, and first-click testing.

We look for a tool that is simple, easy-to-use and free. User satisfaction is the most important aspect of an app and the best way to measure that is through a good usability testing tool. The project is still in its infancy thus we will not need a fancy AI powered usability testing tool. We want something that is able to easily generate reliable data that we can use and improve our app.

We have decide to use UXTweak because it offers a really easy and simple setup to gather user insight.

The following link brings you to our study: [CONUNAV Usability Testing](https://study.uxtweak.com/iosapp/BNJV1jwn7ic2D8uOIvWba)

## 6.5.3 User Group Characteristics/Load Characteristics
The test user group will be Concordia students between the age of 19 to 28. They should be familiar with cellular technology and using a navigation application. The user group is representative of the intended end-users. This will not represent the entirety of the end-users because there are still older or visitors that may use the app such as indicated from our user personas.

## 6.5.4 Test Results

# Usability Testing Preliminary Results

## Overview
[LINK](https://app.uxtweak.com/iosapp/results/BNJV1jwn7ic2D8uOIvWba/JXaf8Zn92srXgH2SOWHWo/overview)

This document summarizes the usability testing results for the application.  
The goal of the test was to evaluate how easily users can complete key tasks and to identify potential usability issues.

---

# Testing Setup

| Item | Description |
|-----|-------------|
| Test Type | Moderated usability testing |
| Participants | 10 users |
| Platform | Android application |
| Environment | Emulator and physical devices |
| Date | YYYY-MM-DD |
| Session Duration | ~20 minutes |

---

# Tasks Tested

| Task ID | Task Description |
|-------|----------------|
| T1 | Create a new account |
| T2 | Log in to the application |
| T3 | Browse available events |
| T4 | Make a reservation |
| T5 | Cancel a reservation |

---

# Usability Metrics

| Metric | Description | Result |
|------|-------------|-------|
| Task Success Rate | Percentage of tasks completed successfully | 85% |
| Average Task Time | Average time users needed to complete tasks | 45 seconds |
| Error Rate | Average number of errors per task | 0.8 |
| User Satisfaction | Average rating given by users (1–5 scale) | 4.2 |
| Learnability | Users able to complete tasks without assistance | 80% |

---

# Task-Level Metrics

| Task | Success Rate | Average Time | Errors |
|-----|--------------|-------------|-------|
| T1 – Account Creation | 90% | 60s | 1 |
| T2 – Login | 100% | 25s | 0 |
| T3 – Browse Events | 95% | 35s | 0 |
| T4 – Reservation | 80% | 55s | 1 |
| T5 – Cancel Reservation | 70% | 65s | 2 |

---

# Key Findings

- Most users successfully completed the **account creation and login** tasks.
- Some users experienced difficulty during the **reservation process**.
- The **cancel reservation feature** was not easily discoverable.

---

# Usability Issues

| Issue | Severity | Description |
|------|---------|-------------|
| Reservation button visibility | Medium | Users took longer to locate the button |
| Cancel reservation location | High | Users struggled to find the feature |
| Lack of confirmation feedback | Low | Users were unsure if actions were successful |

---

# Recommendations

1. Improve the visibility of the **reservation button**.
2. Add clearer navigation for **canceling reservations**.
3. Provide **confirmation messages** after successful actions.

In Release #3 you will add the reports after your UI improvements and compare with the previous ones.

## 6.5.5 Analysis and Actions
Analyze the reports and explain the actions you will take for UI improvements.
In Release #3, include pull requests implementing the actions for UI improvements.
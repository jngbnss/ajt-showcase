# AJT

SSAFY team project · Backend contributions and engineering notes by Jongbin Moon

[한국어](./README.md) · **English**

<table>
<tr><td width="10000">
<p><img src="https://img.shields.io/badge/AI%20KNOWLEDGE%20PLATFORM-2763B4?style=for-the-badge" alt="AI KNOWLEDGE PLATFORM" /></p>
<h3>📚 AJT — AI-Powered Internal Knowledge &amp; Scheduling Platform</h3>
<p><a href="./assets/ajt.png"><img src="./assets/ajt.png" alt="Service screenshot · Wiki management" width="860" /></a><br/><sub>Service screenshot · Wiki management</sub></p>
<p>A service that turns internal documents into an AI-managed wiki and provides access to knowledge and schedules according to user permissions.</p>
<p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security" />
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&amp;logo=hibernate&amp;logoColor=white" alt="JPA" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" /></p>
<p><strong>Engineering focus · Current permissions and conflict handling after authentication</strong></p>
<ul>
<li><strong>Contributions:</strong> Authentication and password management; user, department, scheduling, and inquiry features</li>
<li><strong>Improvements:</strong> Document and wiki access control; scheduling and inquiry conflict handling; account-status and permission revalidation for existing JWTs</li>
</ul>
<p><a href="https://lab.ssafy.com/s15-webmobile2-sub1/S15P11B106"><img src="https://img.shields.io/badge/SOURCE%20CODE-2763B4?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="SOURCE CODE" /></a> <a href="https://www.youtube.com/watch?v=fk7IhHb2eV8"><img src="https://img.shields.io/badge/DEMO-2763B4?style=flat-square&amp;logo=youtube&amp;logoColor=white" alt="DEMO" /></a></p>
</td></tr>
</table>

## Authentication and access control

I worked on authentication, password management, user and department administration, and document/wiki access control. I also improved request handling for changes to account status or permissions after token issuance.

- Revalidated inactive or unapproved account status for existing JWTs
- Refined access control to reflect changes in admin permissions
- Connected user and department scope with document and wiki visibility

## Scheduling and inquiry update conflicts

I improved version-based conflict handling so that a save from an outdated screen would not overwrite newer changes. Existing test records cover successful updates with current versions and conflict responses for stale versions.

These checks are not presented as proof of integrity under every parallel workload.

## Scheduling screen

![AJT scheduling screen](./assets/ajt-schedule.png)

[Service demo](https://www.youtube.com/watch?v=fk7IhHb2eV8)


---

This public showcase contains screenshots and personal contribution notes. Team-wide features are distinguished from my own contributions. Original source links may require access.

[GitHub Profile](https://github.com/jngbnss)

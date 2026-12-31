# AJT

An AI platform for internal knowledge and scheduling.

[한국어](./README.md) · **English**

**I worked on authentication, permissions, users, departments, schedules, inquiries and edit-conflict handling.**

## My contribution

| Area | My work |
| --- | --- |
| Authentication & permissions | Login and password management; revalidation of current account status and permissions. |
| Users & document access | User and department management; document and wiki queries and access control. |
| Schedules & inquiries | Schedule and inquiry APIs, including version-based edit-conflict handling. |

<sub>Within the team’s AI knowledge platform, I worked on authentication, business APIs and document access control.</sub>

## Service screenshot

<a href="./assets/ajt.png"><img src="./assets/ajt.png" alt="Actual service screenshot: wiki management." width="760"></a>

<sub>Actual service screenshot: wiki management.. Team service screenshot; my work is listed above.</sub>

## Engineering notes

### Authentication and access control

**Problem**

Existing login tokens could retain old information after an account was disabled or its role changed.

**Change**

Read current member status and permissions from the database when handling requests and used them to build authentication.

**Evidence**

Added regression tests for 401 responses from disabled or unapproved accounts and 403 responses after an administrator was demoted, using existing tokens.

<sub>Reflecting current account state adds database reads. Incident reduction and latency improvements were not measured.</sub>

### Handling schedule and inquiry edit conflicts

**Problem**

Stale edits could overwrite newer data, and duplicate inquiry replies could surface as generic errors.

**Change**

Connected schedule edit-time tokens to the save path and mapped duplicate inquiry-save conflicts to 409 responses.

**Evidence**

Added tests for successful saves, stale or reused tokens, and inquiry-conflict responses.

<sub>For compatibility, schedule requests without a token bypassed this check. These tests do not establish correctness under all real-database concurrent loads.</sub>

## Tech stack

<p><img src="./assets/java.svg" alt="Java" height="22"> <img src="./assets/spring-boot.svg" alt="Spring Boot" height="22"> <img src="./assets/jpa.svg" alt="JPA" height="22"> <img src="./assets/mysql.svg" alt="MySQL" height="22"></p>

`Spring Security`

## Links

[Demo](https://www.youtube.com/watch?v=fk7IhHb2eV8) · [Source code](https://lab.ssafy.com/s15-webmobile2-sub1/S15P11B106) · [GitHub Profile](https://github.com/jngbnss)

<sub>This repository documents the team service and my contributions. Access to the original source may require permission.</sub>

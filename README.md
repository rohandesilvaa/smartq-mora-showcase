<h1 align="center">SmartQ Mora</h1>

<p align="center">
  <b>A smart queue and online document verification system for new students joining the BIT degree at the University of Moratuwa.</b><br>
  Students get a live queue token, officers verify documents over Zoom, and admins see every outcome in real time.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Vitest-17_tests_passing-6E9F18?logo=vitest&logoColor=white" alt="17 Vitest tests passing">
  <img src="https://img.shields.io/badge/Source-private-555" alt="Source code is private">
</p>

> **This is a showcase repository.** The source code is private. The screenshots and demo come from the real app running locally on a demo database with made-up students and officers.

<p align="center">
  <img src="assets/demo.gif" alt="Demo: a student sees their token and waiting time, an officer verifies six documents and approves, then the admin analytics" width="100%">
  <br>
  <sub>Student → officer → admin, in one flow. <a href="assets/demo.mp4">MP4 version</a>.</sub>
</p>

## The problem

Before registering, every new BIT student has to have their documents (NIC or passport, birth certificate, O/L and A/L certificates, bank receipt …) checked by an officer. Doing this in person means long queues. Doing it over Zoom without a system means students waiting in the dark and officers losing track of who is next.

## What SmartQ Mora does

| Role | What they can do |
|---|---|
| **Student** | See their assigned verification session, join the queue and get a token (e.g. `A1-005`), watch their live position and estimated waiting time, join the officer's Zoom meeting when called, read announcements and messages |
| **Officer** | Run a meeting room with a live queue, see who is being served, tick each document as verified or unverified, then **Approve & Next** or send the student to reverification; reassign students to another officer (e.g. for a language issue); message students |
| **Admin** | Create sessions and officer rooms, manage students, officers and admins, control the officer registration key, and see analytics by session, by document and by student, per academic year |

Students who don't join the queue or the meeting are marked **Not Processed**, and students with an unclear document are moved to a **reverification** session, so nobody falls through the cracks.

## How it works

<img src="assets/architecture.svg" alt="Architecture: student and officer views, Next.js frontend, Express API with JWT cookies, MongoDB" width="100%">

<img src="assets/student-journey.svg" alt="A student's journey: register, assigned to a session, join queue and get a token, Zoom meeting with an officer, verified or moved to reverification" width="100%">

- **Parallel rooms.** Each officer has their own room and token prefix (`A1`, `B1`, `C1`), so several officers verify students at the same time.
- **Live estimates.** Waiting time is estimated from the session's real average verification time once a few students are done.
- **Every attempt is kept.** Each verification attempt records the officer, documents, waiting seconds and verification seconds. Analytics use the latest outcome per student while keeping the full history.
- **Security.** Access tokens (8 hours) and refresh tokens (7 days) in httpOnly cookies, role checks on every route, password reset by emailed code, and an admin-controlled registration key for new officers.
- **Tested.** 17 Vitest + Supertest tests (all passing) cover authentication rules, sessions, the queue and verification workflow, and analytics. They run on an isolated `-test` database.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/student-token.jpg" alt="Student view: token A1-005, queue status, estimated waiting time and queue list"><br><sub>Student: live token, position and waiting time</sub></td>
    <td width="50%"><img src="assets/officer-meeting-room.jpg" alt="Officer meeting room: currently serving student, document checklist and queue list"><br><sub>Officer: meeting room with document checklist</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/admin-analytics.jpg" alt="Admin analytics: students served, approved, reverification, not processed, outcomes per session"><br><sub>Admin: analytics by session</sub></td>
    <td width="50%"><img src="assets/admin-documents.jpg" alt="Admin analytics by document type"><br><sub>Admin: verification by document type</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/admin-students.jpg" alt="Admin analytics: students by verification outcome"><br><sub>Admin: students by outcome</sub></td>
    <td width="50%"><img src="assets/admin-sessions.jpg" alt="Admin settings: sessions list"><br><sub>Admin: sessions</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/officer-reassignment.jpg" alt="Officer: reassign a student to another officer with a reason"><br><sub>Officer: student reassignment</sub></td>
    <td width="50%"><img src="assets/officer-messaging.jpg" alt="Officer: announcements and messages to students"><br><sub>Officer: announcements and messages</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/landing.jpg" alt="Landing page"><br><sub>Landing page</sub></td>
    <td width="50%"><img src="assets/student-schedule.jpg" alt="Student schedule with the current session and token"><br><sub>Student: schedule</sub></td>
  </tr>
</table>

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript, Mongoose, JSON Web Tokens, Nodemailer |
| Database | MongoDB |
| Testing | Vitest, Supertest |

## About the source code

The code is kept private. I'm happy to walk through it in an interview. Reach me through my GitHub profile: [@rohandesilvaa](https://github.com/rohandesilvaa).

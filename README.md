<div align="center">

  <!-- Local Self-Hosted SVG Hero (100% Uptime) -->
  <img src="./banner.svg" width="100%" alt="Harsh Khasgiwale — Full-Stack Software Engineer" />

  <br/><br/>

  <!-- Clean Action Bar (LinkedIn Pre-Filled) -->
  <p>
    <a href="https://www.linkedin.com/in/harsh-khasgiwale-378700259/">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    &nbsp;
    <a href="https://leetcode.com/u/harsh__511">
      <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
    </a>
    &nbsp;
    <a href="mailto:khasgiwale.harsh@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    &nbsp;
    <a href="https://github.com/harsh-1214?tab=repositories">
      <img src="https://img.shields.io/badge/All_Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
    </a>
  </p>

</div>

---

### ⚡ Engineering Overview

<table>
  <tr>
    <td width="58%" valign="top">
      <h4>🧠 How I Build Software</h4>
      <p>
        Computer Science engineer focused on <b>low-latency real-time web applications</b>, distributed background job pipelines, and type-safe full-stack systems.
      </p>
      <ul>
        <li><b>Real-Time Systems:</b> Multi-user collaboration via <code>Socket.IO</code> and 1-on-1 peer-to-peer video streaming with <code>WebRTC (PeerJS)</code>.</li>
        <li><b>Storage Optimization:</b> Built snapshot + delta diffing (<code>diff-match-patch</code>) to cut database write overhead instead of saving full file copies.</li>
        <li><b>Async Workers &amp; Transactions:</b> Offloading heavy execution to <code>BullMQ + Redis</code> queues and enforcing atomic <code>Prisma</code> transactions.</li>
      </ul>
    </td>
    <td width="42%" valign="top">
      <h4>📌 Developer Snapshot</h4>
      <table>
        <tr>
          <td><b>Role</b></td>
          <td>SDE / Full-Stack Engineer</td>
        </tr>
        <tr>
          <td><b>Primary Stack</b></td>
          <td>Next.js 14, React, Node.js, TS</td>
        </tr>
        <tr>
          <td><b>Real-Time</b></td>
          <td>WebSockets, Socket.IO, WebRTC</td>
        </tr>
        <tr>
          <td><b>Data &amp; Queues</b></td>
          <td>MongoDB, Prisma, Redis, BullMQ</td>
        </tr>
        <tr>
          <td><b>DSA</b></td>
          <td>C++ (Sliding Window, Greedy, Trees)</td>
        </tr>
        <tr>
          <td><b>Status</b></td>
          <td>🟢 Open to Full-Time / Internships</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

### 🛠️ Core Tech Stack

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=cpp,ts,js,react,nextjs,redux,tailwind,nodejs,express,mongodb,prisma,redis,docker,git,vercel&perline=15&theme=dark" alt="Tech Stack Icons" />
  </a>
  <br/><br/>
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/WebRTC_(PeerJS)-333333?style=flat-square&logo=webrtc&logoColor=white" alt="WebRTC" />
  <img src="https://img.shields.io/badge/BullMQ_Workers-DC382D?style=flat-square&logo=redis&logoColor=white" alt="BullMQ" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Gemini_Vision_AI-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/Clerk_Auth-6C47FF?style=flat-square&logo=clerk&logoColor=white" alt="Clerk" />
</div>

---

### 🚀 Featured Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💻 CodexUnity</h3>
      <p><i>Real-Time Collaborative Code Editor &amp; Remote Execution Platform</i></p>
      <p>
        <code>React 18</code> <code>Monaco</code> <code>Node.js</code> <code>Socket.IO</code> <code>BullMQ</code> <code>Redis</code> <code>MongoDB</code>
      </p>
      <ul>
        <li>Live multi-cursor room syncing over WebSockets.</li>
        <li>Snapshot + delta version history using <code>diff-match-patch</code>.</li>
        <li>Asynchronous code execution workers via Upstash Redis.</li>
      </ul>
      <details>
        <summary><b>🔍 View System Architecture</b></summary>
        <br/>
        <code>Monaco Editor</code> ➔ <code>Socket.IO Rooms</code> (live broadcast) &amp; <code>diff-match-patch</code> (saves initial snapshot + compact deltas in MongoDB). Code runs are queued via <code>BullMQ + Redis</code> to isolated worker processes calling <code>OnlineCompiler API</code>.
      </details>
      <br/>
      <p>
        <a href="https://codex-unity-client-five.vercel.app"><b>🌐 Live Demo ↗</b></a> &nbsp;|&nbsp;
        <a href="https://github.com/harsh-1214/CodexUnity"><b>📂 Source Code ↗</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🩺 MediMeet</h3>
      <p><i>Doctor-Patient Appointment &amp; 1-on-1 Video Consultation App</i></p>
      <p>
        <code>Next.js 14</code> <code>TypeScript</code> <code>Prisma</code> <code>MongoDB</code> <code>PeerJS</code> <code>Clerk</code>
      </p>
      <ul>
        <li>Peer-to-peer 1-on-1 WebRTC video calls via PeerJS + <code>sendBeacon</code> cleanup.</li>
        <li>Zero double-bookings using atomic Prisma <code>$transaction</code> locks.</li>
        <li>Automated user syncing via Clerk &amp; Svix webhooks.</li>
      </ul>
      <details>
        <summary><b>🔍 View System Architecture</b></summary>
        <br/>
        <code>Next.js App Router</code> + <code>Clerk Auth</code> (synced via <code>Svix</code> webhooks to MongoDB). Slot reservations execute inside atomic <code>Prisma $transaction</code> blocks. Media streams route peer-to-peer via <code>PeerJS</code> with isolated local/remote stream hooks.
      </details>
      <br/>
      <p>
        <a href="https://medimeet-eta.vercel.app"><b>🌐 Live Demo ↗</b></a> &nbsp;|&nbsp;
        <a href="https://github.com/harsh-1214"><b>📂 Source Code ↗</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>📄 Document Expiry Tracker — <i>AI-Powered Compliance &amp; Renewal Manager</i></h3>
      <p>
        <code>Next.js 14</code> <code>Gemini Vision AI</code> <code>HTML5 Canvas</code> <code>Google Calendar API</code> <code>Clerk</code>
      </p>
      <p>
        Extracts expiration dates and metadata from uploaded IDs/documents using <b>Gemini Vision AI</b>, compresses images client-side via <b>HTML5 Canvas JPEG encoding</b> before upload, and schedules automated renewal alerts directly into <b>Google Calendar</b> via OAuth.
      </p>
      <p>
        <a href="https://document-expiry-tracker-iota.vercel.app"><b>🌐 Live Demo ↗</b></a> &nbsp;|&nbsp;
        <a href="https://github.com/harsh-1214/document-expiry-tracker"><b>📂 Source Code ↗</b></a>
      </p>
    </td>
  </tr>
</table>

---

### 🧩 Algorithmic Problem Solving (C++)

<div align="center">
  <!-- Shows ONLY Solved Count & Difficulty Breakdown (Hides Rank & Contest Rating) -->
  <a href="https://leetcode.com/u/harsh__511/">
    <img src="https://leetcard.jacoblin.cool/harsh__511?theme=dark&font=JetBrains%20Mono&hide=ranking&border=0&radius=12" alt="LeetCode Solved Problems" />
  </a>
</div>

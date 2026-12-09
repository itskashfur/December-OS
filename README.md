<div align="center">

  <h1>🗓️ December OS</h1>
  <p><strong>A responsive, installable-style Personal Discipline System</strong></p>

  <p>
    <a href="https://your-december-os-demo.netlify.app" target="_blank">
      <img src="https://img.shields.io/badge/🚀_Live_Demo-Open_App-00C7B7?style=for-the-badge" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/PWA-Ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA Ready" />
    <img src="https://img.shields.io/badge/Supabase-Optional_Sync-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  </p>

  <p>
    <em>Track your habits, spiritual routines, fitness, meals, finances, and learning — all in one unified dashboard.</em>
  </p>

</div>

<hr />

<h2>📸 Preview</h2>

<p>Get a quick look at the dashboard layout, daily logging flow, and progress insights:</p>

<div align="center">
  <img src="./assets/screenshot-dashboard.png" alt="December OS Main Dashboard" width="100%" />
  <p><sub><strong>Main Dashboard</strong> — Unified view of daily habits, routines, and progress</sub></p>
</div>

<br />

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="./assets/screenshot-tracking.png" alt="Habits, Fitness, and Meals Tracking" width="100%" />
      <p><sub><strong>Daily Tracking</strong> — Habits, prayers, workouts, meals &amp; screen time</sub></p>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="./assets/screenshot-insights.png" alt="Finance, Learning, and Analytics" width="100%" />
      <p><sub><strong>Finance &amp; Insights</strong> — Expenses, learning projects &amp; visual charts</sub></p>
    </td>
  </tr>
</table>

<hr />

<h2>✨ Included Tracking Modules</h2>

<p>December OS brings every core area of personal growth into one clean, offline-capable workspace:</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧘 Habits &amp; Spiritual</h4>
      <ul>
        <li>Daily measurements &amp; habit streaks</li>
        <li>Five daily prayers &amp; spiritual routines</li>
        <li>Daily personal journal &amp; reflections</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>💪 Health &amp; Nutrition</h4>
      <ul>
        <li>Fitness &amp; workout logging</li>
        <li>Meal calories &amp; macro tracking</li>
        <li>Screen-time &amp; social media logs</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📚 Productivity &amp; Growth</h4>
      <ul>
        <li>Daily schedule &amp; time-blocking</li>
        <li>Projects &amp; active learning tracker</li>
        <li>Book &amp; article reading summaries</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📊 Finance &amp; Insights</h4>
      <ul>
        <li>Income &amp; expense tracking</li>
        <li>Visual progress analytics</li>
        <li>Full JSON data export &amp; import</li>
      </ul>
    </td>
  </tr>
</table>

<hr />

<h2>🚀 Getting Started</h2>

<h3>1. Run Locally</h3>
<ol>
  <li>Extract the downloaded ZIP archive.</li>
  <li>Open <code>index.html</code> directly in any modern browser.</li>
  <li>
    <em>(Recommended)</em> For full PWA and service-worker support, serve via a local static server:
    <pre><code>python -m http.server 8000</code></pre>
    Then visit <code>http://localhost:8000</code>.
  </li>
</ol>

<blockquote>
  <strong>💾 Local Storage Note:</strong> By default, data is saved locally in your browser via <code>localStorage</code>. Export a JSON backup regularly to avoid accidental data loss.
</blockquote>

<h3>2. Deploy to Netlify</h3>
<ol>
  <li>Push the contents of this repository to GitHub.</li>
  <li>In Netlify, select <strong>Add new site → Import an existing project</strong> and connect your repo.</li>
  <li>Leave the <strong>Build command</strong> blank and set the <strong>Publish directory</strong> to <code>.</code> (or drag the folder directly into <em>Netlify Drop</em>).</li>
  <li>Deploy, open the live HTTPS URL on your phone, and tap <strong>Add to Home Screen</strong> / <strong>Install app</strong>.</li>
</ol>

<hr />

<h2>☁️ Optional: Enable Cloud Sync (Supabase)</h2>

<p>Without cloud sync, your data stays on a single browser/device. Connect <strong>Supabase</strong> to sync your account across devices:</p>

<details>
  <summary><strong>Click to expand Supabase setup instructions</strong></summary>
  <br />
  <ol>
    <li>Create a free project at <a href="https://supabase.com">Supabase</a>.</li>
    <li>Open the <strong>SQL Editor</strong> and execute the contents of <code>supabase-schema.sql</code>.</li>
    <li>Navigate to <strong>Project Settings → API</strong> and copy your <strong>Project URL</strong> and <strong>anon / publishable key</strong> (<em>never use the service-role key in a browser</em>).</li>
    <li>In December OS, open <strong>Settings &amp; sync</strong>, paste your URL and anon key, and click <strong>Connect cloud configuration</strong>.</li>
    <li>Sign up or log in with the same email and password on each device.</li>
  </ol>
</details>

<blockquote>
  <strong>⚠️ Important Sync Behaviour:</strong> This starter stores app data as a single JSON document per user. Avoid editing the same account simultaneously on multiple devices, as the latest full-document sync can overwrite newer changes from another device. Export backups periodically.
</blockquote>

<hr />

<h2>📌 Limitations &amp; Scope</h2>

<ul>
  <li><strong>Manual Screen-Time Entry:</strong> Browsers cannot silently read app usage statistics from other mobile/desktop apps.</li>
  <li><strong>Lightweight &amp; Dependency-Free:</strong> Does not include an external calorie database, wearable integrations, or push notifications.</li>
  <li><strong>Personal Starter Tool:</strong> Built for personal discipline and self-tracking—not intended as a medical or financial advisory product.</li>
</ul>

<hr />

<h2>🤝 Contributing</h2>

<p>Contributions, feature ideas, and bug reports are welcome! Keep changes lightweight and aligned with the zero-bloat philosophy of December OS:</p>

<ol>
  <li><strong>Fork</strong> the repository and create a new branch (<code>git checkout -b feat/your-improvement</code>).</li>
  <li><strong>Test</strong> your changes locally across desktop and mobile viewports, checking both offline <code>localStorage</code> and sync behavior.</li>
  <li><strong>Commit</strong> with clear messages (<code>git commit -m "Add habit streak reset option"</code>).</li>
  <li><strong>Open a Pull Request</strong> describing what changed and why.</li>
</ol>

<hr />

<h2>📄 License</h2>

<p>This project is licensed under the <strong>MIT License</strong>.</p>

<details>
  <summary><strong>View full MIT License text</strong></summary>
  <br />
  <pre><code>MIT License

Copyright (c) [2026] [Kashfur Rahman]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.</code></pre>
</details>

<div align="center">
  <br />
  <p><sub>Built with ❤️ for intentional daily habits and personal clarity.</sub></p>
</div>

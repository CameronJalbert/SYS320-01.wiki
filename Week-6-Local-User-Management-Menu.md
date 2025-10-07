<html>
<body>
<h1>🧩 PowerShell User &amp; Event Log Management Lab</h1>
<h3>Full Technical Walkthrough &amp; Implementation Guide</h3>
<p><strong>Course:</strong> SYS320 – Windows Scripting &amp; Automation<br>
<strong>Student:</strong> Cameron Jalbert</p>
<hr>
<h2>🧠 Objective</h2>
<p>This lab demonstrates modular PowerShell scripting by combining multiple <code inline="">.ps1</code> scripts into a single integrated tool.<br>
The system manages local users, performs password validation, retrieves event logs, and detects “at-risk” accounts.</p>
<p><strong>Key learning objectives:</strong></p>
<ul>
<li>
<p>Build reusable PowerShell modules.</p>
</li>
<li>
<p>Use <code inline="">dot-sourcing</code> to load scripts dynamically.</p>
</li>
<li>
<p>Parse Windows Event Logs using filters and event IDs.</p>
</li>
<li>
<p>Implement structured input validation.</p>
</li>
</ul>
<hr>
<h2>⚙️ Execution Environment Setup</h2>
<h3>1️⃣ Allow Unsigned Scripts to Run</h3>
<p>PowerShell blocks unsigned scripts by default. You can relax this restriction safely using <strong>RemoteSigned</strong>.</p>
<h4>Option A – Current User (recommended)</h4>
<p>Applies only to your profile and current PowerShell sessions:</p>
<pre><code class="language-powershell">Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
</code></pre>
<h4>Option B – Local Machine (system-wide)</h4>
<p>Applies to all users and files.<br>
Use this only inside your virtual machine:</p>
<pre><code class="language-powershell">Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine -Force
</code></pre>
<p><strong>What this does:</strong><br>
These commands modify PowerShell’s execution policy registry key.<br>
<code inline="">RemoteSigned</code> allows any <strong>locally created</strong> <code inline="">.ps1</code> scripts to execute, while still blocking unsigned files downloaded from the internet.</p>
<hr>
<h3>2️⃣ Unblock Downloaded Files</h3>
<p>When Windows detects downloaded content, it adds a “Zone.Identifier” data stream marking it unsafe.<br>
To remove this marker from all your lab scripts:</p>
<pre><code class="language-powershell">Unblock-File -Path .\*.ps1
</code></pre>
<p><strong>Why:</strong><br>
Even under <code inline="">RemoteSigned</code>, files downloaded from GitHub or a browser stay blocked until this metadata is cleared.</p>
<hr>
<h3>3️⃣ Run the Main Script</h3>
<p>After unblocking and setting the policy:</p>
<pre><code class="language-powershell">.\main-1.ps1
</code></pre>
<hr>
<h2>📁 Repository Structure</h2>
<pre><code>/PowerShell-User-Management
│
├── main-1.ps1              # Main interactive menu &amp; control loop
├── Users.ps1               # Local user management functions
├── Event-Logs.ps1          # Logon/logoff and failed login retrieval
├── String-Helper.ps1       # String and password helper utilities
└── TestChkUsr.ps1          # Optional test file for checkUser()
</code></pre>
<hr>
<h2>🔧 Script Relationships</h2>
<pre><code>┌────────────────────┐
│ main-1.ps1         │  ← main menu controller
└───────┬────────────┘
        │ dot-sources dependencies
        ▼
┌────────────┐   ┌────────────────┐   ┌────────────────────┐
│ Users.ps1  │   │ String-Helper  │   │ Event-Logs.ps1     │
│ checkUser()│   │ checkPassword()│   │ getLogInAndOffs() │
│ CRUD funcs │   │ getMatchingLines│   │ getFailedLogins() │
└────────────┘   └────────────────┘   └────────────────────┘
</code></pre>
<p>Each helper script defines <strong>functions only</strong>, imported at runtime using:</p>
<pre><code class="language-powershell">. (Join-Path $PSScriptRoot 'Filename.ps1')
</code></pre>
<hr>
<h2>🧩 Users.ps1</h2>
<h3><code inline="">checkUser($name)</code></h3>
<pre><code class="language-powershell">function checkUser($name) {
    if ([string]::IsNullOrWhiteSpace($name)) { return $false }
    return [bool](Get-LocalUser -Name $name -ErrorAction SilentlyContinue)
}
</code></pre>
<p><strong>How it works:</strong></p>
<ul>
<li>
<p>Queries local SAM (Security Account Manager) via <code inline="">Get-LocalUser</code>.</p>
</li>
<li>
<p>Returns <code inline="">$true</code> if the user exists; <code inline="">$false</code> otherwise.</p>
</li>
<li>
<p>Used before creating, removing, enabling, or disabling users.</p>
</li>
</ul>
<hr>
<h2>🧩 String-Helper.ps1</h2>
<h3><code inline="">checkPassword($pw)</code></h3>
<pre><code class="language-powershell">function checkPassword($pw) {
    $s = if ($pw -is [System.Security.SecureString]) {
        $ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($pw)
        try { [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr) }
        finally { [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr) }
    } else { [string]$pw }

    if ([string]::IsNullOrWhiteSpace($s)) { return $false }
    return [bool]($s -match '^(?=.*[A-Za-z])(?=.*\d)(?=.*[^A-Za-z0-9]).{6,}$')
}
</code></pre>
<p><strong>Explanation:</strong></p>
<ul>
<li>
<p>Converts a <code inline="">SecureString</code> to plaintext for validation.</p>
</li>
<li>
<p>Uses a regex enforcing:</p>
<ul>
<li>
<p>At least one letter</p>
</li>
<li>
<p>At least one digit</p>
</li>
<li>
<p>At least one special character</p>
</li>
<li>
<p>Minimum length of 6</p>
</li>
</ul>
</li>
<li>
<p>Returns a Boolean result.</p>
</li>
</ul>
<hr>
<h2>🧩 Event-Logs.ps1</h2>
<h3><code inline="">getLogInAndOffs($timeBack)</code></h3>
<ul>
<li>
<p>Reads from the <strong>System</strong> event log.</p>
</li>
<li>
<p>Filters by source <code inline="">Microsoft-Windows-Winlogon</code>.</p>
</li>
<li>
<p>Matches:</p>
<ul>
<li>
<p><code inline="">InstanceID 7001</code> → Logon</p>
</li>
<li>
<p><code inline="">InstanceID 7002</code> → Logoff</p>
</li>
</ul>
</li>
<li>
<p>Builds a <code inline="">[pscustomobject]</code> table with <code inline="">Time</code>, <code inline="">Id</code>, <code inline="">Event</code>, and <code inline="">User</code>.</p>
</li>
</ul>
<h3><code inline="">getFailedLogins($timeBack)</code></h3>
<ul>
<li>
<p>Reads from the <strong>Security</strong> log.</p>
</li>
<li>
<p>Filters <code inline="">InstanceID 4625</code> (Failed Logins).</p>
</li>
<li>
<p>Uses <code inline="">getMatchingLines</code> from <code inline="">String-Helper.ps1</code> to parse usernames.</p>
</li>
<li>
<p>Returns objects containing <code inline="">Time</code>, <code inline="">Id</code>, <code inline="">Event</code>, and <code inline="">User</code>.</p>
</li>
</ul>
<hr>
<h2>🧩 main-1.ps1</h2>
<h3>Imports</h3>
<pre><code class="language-powershell">. (Join-Path $PSScriptRoot String-Helper.ps1)
. (Join-Path $PSScriptRoot Users.ps1)
. (Join-Path $PSScriptRoot Event-Logs.ps1)
</code></pre>
<h3>Control Flow</h3>
<ul>
<li>
<p>Displays a persistent menu in a <code inline="">while</code> loop.</p>
</li>
<li>
<p>Uses branching (<code inline="">if</code> / <code inline="">elseif</code>) for each option.</p>
</li>
<li>
<p>Validates user input with <code inline="">TryParse()</code> for numeric values.</p>
</li>
<li>
<p>Handles invalid selections in a final <code inline="">else</code> statement.</p>
</li>
</ul>
<hr>
<h2>🔢 Menu Options (Summary)</h2>

Option | Description | Core Function(s)
-- | -- | --
1 | List enabled users | `Get-LocalUser
2 | List disabled users | `Get-LocalUser
3 | Create a user | checkUser, checkPassword, createAUser
4 | Remove a user | checkUser, removeAUser
5 | Enable a user | enableAUser
6 | Disable a user | disableAUser
7 | Get logon/logoff logs | getLogInAndOffs
8 | Get failed login logs | getFailedLogins
10 | List at-risk users | Aggregated 4625 events



<h2>🔚 End of Lab Guide</h2>



</body>
</html>
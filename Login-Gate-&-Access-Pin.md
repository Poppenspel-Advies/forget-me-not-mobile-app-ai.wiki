<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 ForgetMeNot AI™ — Login Gate &amp; Access PIN</h1><h2><strong>Secure Access to Your Predictive Memory</strong></h2><p>ForgetMeNot AI™ begins with a dedicated <strong>Login Gate</strong> that controls access to the application.</p><p>The authentication experience has two distinct layers:</p><p><strong>Account Authentication → ForgetMeNot AI™ Access PIN</strong></p><p>The first layer authenticates the user's account through <strong>Firebase Authentication</strong> using Gmail/email credentials and password.</p><p>The second layer provides an additional <strong>Access PIN</strong> associated with the ForgetMeNot AI™ experience and its Firebase-backed data access.</p><p>Together, these create a two-step access experience before the user reaches their personal ForgetMeNot AI™ environment.</p><hr><h1>🚪 1. Login Gate</h1><p><img src="https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/LoginPage_web.png" alt="ForgetMeNot AI™ — Login Gate"></p><p> <h3> The <strong> Login Gate</strong> is the entry point for ForgetMeNot AI™ with Rotating Logo and Video Background. </p> </h3> <p>Existing users can authenticate using their registered Gmail/email user ID and password through <strong>Firebase Authentication</strong>.</p><h3>🔑 Login</h3><p>The Login Gate provides:</p><ul><li><p>📧 <strong>Gmail / Email User ID</strong></p></li><li><p>🔒 <strong>Password</strong></p></li><li><p>🔥 <strong>Firebase Authentication</strong></p></li><li><p>🚪 <strong>Secure application entry</strong></p></li></ul><p>After successful authentication, the application can identify the authenticated user and load the corresponding ForgetMeNot AI™ experience.</p><hr><h1>🆕 Create Account</h1><p>New users can select <strong>Create Account</strong> directly from the Login Gate.</p><p>The account creation flow allows a new ForgetMeNot AI™ user to establish their authentication credentials before accessing the application.</p><pre><code class="language-text">                
             LOGIN GATE
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   EXISTING USER         NEW USER
        │                   │
        ▼                   ▼
     LOGIN            CREATE ACCOUNT
        │                   │
        └─────────┬─────────┘
                  ▼
        FIREBASE AUTHENTICATION
                  │
                  ▼
          FORGETMENOT AI™

</code></pre><hr><h1>🔄 Forgot Password</h1><p>The Login Gate also provides a <strong>Forgot Password</strong> pathway.</p><p>If an existing user cannot remember their account password, they can initiate the password-recovery process rather than creating another account.</p><pre><code class="language-text">

 LOGIN GATE
    │
    ▼
FORGOT PASSWORD
    │
    ▼
ACCOUNT RECOVERY
    │
    ▼
PASSWORD RESET
    │
    ▼
 LOGIN

</code></pre><p>This keeps account recovery separate from the additional ForgetMeNot AI™ Access PIN.</p><hr><h1>🛡️ 2. ForgetMeNot AI™ Access PIN</h1><p>After account authentication, ForgetMeNot AI™ presents the <strong>Access PIN</strong> layer.</p><p><img src="https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/AccessTokenPage-web.png" alt="ForgetMeNot AI™ — Access PIN"></p><p>The Access PIN provides an additional application-level access step after the user's Firebase account authentication.</p><p>The user enters their configured PIN to continue into the protected ForgetMeNot AI™ experience.</p><h3>🔢 Access PIN</h3><p>The Access PIN screen provides:</p><ul><li><p>🔢 <strong>PIN entry</strong></p></li><li><p>🛡️ <strong>Additional access layer</strong></p></li><li><p>🔥 <strong>Firebase-backed application data context</strong></p></li><li><p>🔄 <strong>Reset PIN functionality</strong></p></li><li><p>🚪 <strong>Protected entry into ForgetMeNot AI™</strong></p></li></ul><hr><h1>🔄 Reset Access PIN</h1><p>If the user forgets their Access PIN, the Access PIN screen provides a <strong>Reset PIN</strong> pathway.</p><p>This is separate from the <strong>Forgot Password</strong> functionality on the Login Gate.</p><h3>Account Password vs. Access PIN</h3>

Credential | Purpose | Recovery
-- | -- | --
📧 Email/Gmail + Password | Firebase account authentication | Forgot Password
🔢 Access PIN | Additional ForgetMeNot AI™ access layer | Reset PIN

<p>Keeping the two flows separate makes the distinction between <strong>account authentication</strong> and <strong>application access</strong> clear to the user.</p><hr><h1>🔥 Firebase Authentication &amp; Database Context</h1><p>The ForgetMeNot AI™ access architecture uses Firebase as part of the application's authentication and persistent data environment.</p><p>The high-level flow is:</p><pre><code class="language-text">       
       
       USER
         │
         ▼
┌───────────────────────┐
│      LOGIN GATE       │
│                       │
│ Email / Gmail         │
│ Password              │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ FIREBASE AUTHENTIC.   │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│    ACCESS PIN GATE    │
│                       │
│      • • • •          │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│    FORGETMENOT AI™    │
│                       │
│ Home • Memory •       │
│ Predictive Experience │
└───────────────────────┘

</code></pre><p>The authenticated user identity is then used by the application to provide the user's corresponding ForgetMeNot AI™ environment and stored signals.</p><hr><h1>👤 New User Journey</h1><p>For a new user, the experience begins with account creation:</p><pre><code class="language-text">

CREATE ACCOUNT
      ↓
EMAIL / GMAIL
      ↓
PASSWORD
      ↓
FIREBASE AUTHENTICATION
      ↓
ACCESS PIN SETUP
      ↓
FORGETMENOT AI™

</code></pre><p>This establishes the user's authenticated account before entering the application.</p><hr><h1>🔐 Returning User Journey</h1><p>For an existing user:</p><pre><code class="language-text">

LOGIN
  ↓
FIREBASE AUTHENTICATION
  ↓
ACCESS PIN
  ↓
FORGETMENOT AI™

</code></pre><p>If credentials are forgotten, the user has separate recovery paths:</p><p><strong>Forgot Password</strong> → Account credential recovery</p><p><strong>Reset PIN</strong> → ForgetMeNot AI™ Access PIN recovery</p><hr><h1>🧠 Two-Layer Access Model</h1><p>ForgetMeNot AI™ therefore presents two distinct access checkpoints:</p><h3><strong>Layer 01 — Identity</strong></h3><p><strong>Who is the user?</strong></p><p>Firebase Authentication verifies the user's registered email/Gmail account and password.</p><h3><strong>Layer 02 — Application Access</strong></h3><p><strong>Can the authenticated user proceed into the protected ForgetMeNot AI™ experience?</strong></p><p>The configured Access PIN provides the additional application-level gate.</p><hr><h1>✨ ForgetMeNot AI™ Secure Entry</h1><pre><code class="language-text">       
     
      🔐 LOGIN GATE
             │
             ▼
    FIREBASE AUTHENTICATION
             │
             ▼
       🔢 ACCESS PIN
             │
             ▼
      🧠 FORGETMENOT AI™
             │
      ┌──────┴──────┐
      ▼             ▼
   MEMORY       PREDICTION

</code></pre><h3>**Authenticate the User.</h3><p>Protect the Experience.<br>Preserve the Memory.**</p><p>The Login Gate and Access PIN together establish the protected entry experience for ForgetMeNot AI™.</p></body></html><!--EndFragment-->
</body>
</html>
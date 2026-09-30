<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📅 ForgetMeNot AI™ — Events Screen</h1><h2><strong>Connect Your Calendar. Understand Your Week.</strong></h2><p>The <strong>Events Screen</strong> connects ForgetMeNot AI™ with the logged-in user's <strong>Google Calendar</strong>.</p><p>The screen has two primary states:</p><ol><li><p><strong>Calendar Access Not Granted</strong> — the user is asked for permission to access their Google Calendar.</p></li><li><p><strong>Calendar Access Granted</strong> — ForgetMeNot AI™ displays the user's calendar events and meetings for the upcoming one-week period.</p></li></ol><p>The user remains in control of calendar access and can <strong>revoke calendar access from within the application at any time</strong>.</p><hr><h1>🔐 1. Calendar Access Not Granted</h1><p>When the logged-in user has not yet provided calendar permission, the Events Screen displays the calendar access request.</p><p><img src="https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-GoogleCalendarEventScreen-web.png" alt="ForgetMeNot AI™ — Events Screen: Calendar Access Not Granted"></p><p>The screen explains that ForgetMeNot AI™ requires the user's permission before it can access their Google Calendar.</p><h3>📅 Request Calendar Access</h3><p>The user can choose to grant calendar access through the Google authorization flow.</p><p>The permission is explicitly associated with the <strong>logged-in user's Google/Gmail calendar account</strong>.</p><pre><code class="language-text">

LOGGED-IN USER
       │
       ▼
  EVENTS SCREEN
       │
       ▼
CALENDAR ACCESS REQUEST
       │
       ▼
GOOGLE PERMISSION
       │
   ┌───┴────┐
   ▼        ▼
ALLOW     DENY
   │
   ▼
CALENDAR CONNECTED

</code></pre><p>Until permission is granted, the application does not display the user's Google Calendar event details.</p><hr><h1>📆 2. Calendar Access Granted</h1><p>Once the user grants permission, the Events Screen can access the authorized Google Calendar and display the user's calendar information.</p><p><img src="https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/FotgetMeNot-GoogleCalendarConnected-Web.png" alt="ForgetMeNot AI™ — Events Screen: Calendar Access Granted"></p><p>The connected view displays the user's calendar events for the <strong>upcoming one-week period</strong>, including scheduled meetings and other calendar entries available through the authorized calendar.</p><h3>The Events Screen can display:</h3><ul><li><p>📅 Event date</p></li><li><p>⏰ Event time</p></li><li><p>📝 Event title</p></li><li><p>👥 Meeting / event information</p></li><li><p>📍 Available event or location information</p></li><li><p>🔗 Available meeting/event details</p></li><li><p>📆 Events across the one-week calendar view</p></li></ul><p>This gives ForgetMeNot AI™ a temporal context layer that can complement the user's other contextual signals.</p><hr><h1>🗓️ One-Week Calendar View</h1><p>The Events Screen organizes the retrieved calendar information across a <strong>one-week period</strong>.</p><p>Conceptually:</p><pre><code class="language-text">        

         GOOGLE CALENDAR
               │
               ▼
       AUTHORIZED ACCESS
               │
               ▼
        ONE-WEEK WINDOW
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
   DAY 1     DAY 2     DAY 3
     │         │         │
   EVENTS    EVENTS    EVENTS
     │         │         │
     └─────────┼─────────┘
               │
              ...
               │
               ▼
             DAY 7
             EVENTS

</code></pre><p>The user can therefore see their upcoming meetings and scheduled events in one place within ForgetMeNot AI™.</p><hr><h1>🧠 Calendar as Context</h1><p>The Events Screen provides more than a calendar display.</p><p>Calendar events can provide <strong>time-based context</strong> for the ForgetMeNot AI™ experience.</p><p>For example:</p><pre><code class="language-text">

CALENDAR EVENT
      │
      ▼
DATE + TIME
      │
      ▼
CONTEXT
      │
      ▼
PREDICTIVE AWARENESS

</code></pre><p>The calendar therefore becomes one of the contextual sources available within the broader ForgetMeNot AI™ experience.</p><hr><h1>🔓 Revoke Calendar Access</h1><p>The user retains control over the calendar connection.</p><p>When calendar access has been granted, the Events Screen provides a <strong>Revoke Calendar Access</strong> option within the application.</p><p>The user can use this option whenever they no longer want ForgetMeNot AI™ to have calendar access.</p><pre><code class="language-text">

CALENDAR CONNECTED
        │
        ▼
EVENTS SCREEN
        │
        ▼
REVOKE CALENDAR ACCESS
        │
        ▼
ACCESS REMOVED
        │
        ▼
CALENDAR ACCESS REQUEST

</code></pre><p>This means calendar access is not intended to be a permanent, irreversible setting.</p><hr><h1>🔄 Calendar Access Lifecycle</h1><p>The complete Events experience can be represented as:</p><pre><code class="language-text">       
       
      LOGGED-IN USER
              │
              ▼
        EVENTS SCREEN
              │
       ┌──────┴──────┐
       │             │
       ▼             ▼
   NO ACCESS      ACCESS GRANTED
       │             │
       ▼             ▼
 REQUEST ACCESS   GOOGLE CALENDAR
       │             │
       └──────┬──────┘
              ▼
       ONE-WEEK EVENTS
              │
              ▼
      MEETINGS + EVENTS
              │
              ▼
       REVOKE ACCESS
              │
              ▼
          NO ACCESS

</code></pre><hr><h1>🔐 User Permission &amp; Control</h1><p>The Events Screen follows a permission-based model:</p>

State | Events Screen Behavior
-- | --
🔒 No Permission | Shows calendar access request
🔑 Permission Granted | Retrieves and displays authorized calendar events
📅 Calendar Connected | Shows the upcoming one-week schedule
🔓 Revoke Selected | Removes the application's calendar access state
🔒 After Revocation | Returns to the calendar access state

<p>The user therefore decides whether their Google Calendar is connected to ForgetMeNot AI™.</p><hr><h1>✨ Events Screen Philosophy</h1><p>The Events Screen creates a simple connection between the user's <strong>calendar and contextual awareness</strong>:</p><h3><strong>Ask Permission → Connect Calendar → See Your Week → Understand Context → Revoke Anytime</strong></h3><p>It gives ForgetMeNot AI™ access to an important source of time-based information while keeping the calendar connection under the user's control.</p><h2>📅 ForgetMeNot AI™ — Events</h2><p><strong>Google Calendar → User Permission → One-Week Events → Context → Predictive Awareness</strong></p><h3><strong>Your calendar becomes part of the context — only when you choose to connect it.</strong></h3></body></html><!--EndFragment-->
</body>
</html>
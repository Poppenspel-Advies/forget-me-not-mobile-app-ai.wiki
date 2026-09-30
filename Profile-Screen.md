# 👤 ForgetMeNot AI™ — Profile Screen

> **Your identity. Your context. Your preferences. Your connection to ForgetMeNot AI.**

The **Profile** screen is the personal control and contextual discovery area of **ForgetMeNot AI™**.

It combines the user's profile information, recent contextual signals, Gemini-powered local discovery, dynamic trip planning, developer communication, and account controls within one navigation destination.

The Profile screen connects four major experiences:

1. 👤 **User Profile & Profile Image**
2. 🍽️ **Gemini-Powered Nearby Restaurant Discovery**
3. 🗺️ **Dynamic 3-Day Trip Planner**
4. 💬 **Developer Communication & Sign Out**

The Profile experience is designed to combine **personal identity + contextual memory + location-aware discovery + travel planning + account management**.

---

# 📸 Profile Screen Architecture

```text id="q7r5mx"
                    👤 PROFILE
                       │
       ┌───────────────┼────────────────┐
       │               │                │
       ▼               ▼                ▼
   PROFILE        CONTEXTUAL        TRIP PLANNER
   IDENTITY       DISCOVERY
       │               │                │
       │               ▼                ▼
       │        🍽️ RESTAURANTS      🗺️ 3 DAYS
       │        ⭐ STARS             📍 PLACES
       │        💰 PRICE            ✨ GEMINI
       │        📍 LOCATION
       │
       ▼
   FIREBASE
   DATABASE
       │
       └──────────────┬─────────────────┘
                      ▼
              💬 DEV TEAM / EMAIL
                      │
                      ▼
                  🚪 SIGN OUT
```

---

# 👤 1. User Profile & Profile Image

![ForgetMeNot AI — Profile Image](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage1-web.png)

The Profile screen provides the user with a personal profile area.

The user can upload a **profile image**, which becomes part of their ForgetMeNot AI profile.

The profile-image workflow is:

```text id="l8z4cw"
USER
  ↓
SELECT PROFILE IMAGE
  ↓
UPLOAD
  ↓
DATABASE
  ↓
USER PROFILE
  ↓
PROFILE SCREEN
```

The uploaded profile image is saved in the application's database so that the user's profile information can persist across sessions.

### Profile Identity

The profile area can represent the authenticated user's personal application identity, providing a consistent user-specific experience throughout ForgetMeNot AI.

---

# 🧠 2. Recent Signals + Gemini Local Discovery

The Profile screen also connects the user's recent contextual information with **Gemini-powered local discovery**.

It uses the user's **last two signals** as contextual inputs and combines them with **Google Maps / Google location information** to generate nearby restaurant suggestions.

```text id="f1g4yt"
        LAST 2 USER SIGNALS
                 │
                 ▼
          GEMINI FLASH
                 │
        ┌────────┴────────┐
        ▼                 ▼
 GOOGLE LOCATION     GOOGLE MAPS
        │                 │
        └────────┬────────┘
                 ▼
        NEARBY RESTAURANTS
                 │
                 ▼
       GEMINI RECOMMENDATION
                 │
       ┌─────────┼─────────┐
       ▼         ▼         ▼
      🍽️        ⭐        💰
    Cuisine     Stars      Price
```

The system can use the user's recent signals as contextual information when generating local discovery suggestions.

---

# 📍 Google Location Context

The local discovery experience uses location information to identify places near the user.

The location layer can provide contextual information such as:

* 📍 Current / relevant location
* 📏 Nearby places
* 🗺️ Map-based location context
* 🍽️ Restaurant locations
* ⭐ Restaurant ratings
* 💰 Price information

The location information provides the geographical context, while Gemini provides the AI-driven recommendation layer.

---

# 🍽️ Gemini-Powered Restaurant Discovery

![ForgetMeNot AI — Gemini Restaurant Discovery](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage2-web.png) 

![alt](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage3-web.png)

Gemini Flash can generate dynamic restaurant suggestions based on the available contextual and location information.

The restaurant discovery experience focuses on **fine-dining suggestions**, including cuisines such as:

* 🇮🇹 **Italian**
* 🇪🇸 **Spanish**
* 🇺🇸 **US / American**

The recommendations can include dynamic information such as:

| Restaurant Information  | Purpose                                 |
| ----------------------- | --------------------------------------- |
| 🍽️ **Restaurant Name** | Identifies the suggested venue          |
| 🍝 **Cuisine**          | Italian, Spanish, US/American, etc.     |
| ⭐ **Stars / Rating**    | Displays available rating information   |
| 💰 **Price**            | Shows available price-level information |
| 📍 **Location**         | Shows where the restaurant is located   |
| 🗺️ **Map Context**     | Provides geographic context             |

The suggestions are dynamic rather than being a permanently fixed restaurant list.

---

# 🔄 Restaurant Intelligence Flow

```text id="n7t8gz"
USER CONTEXT
     │
     ▼
LAST TWO SIGNALS
     │
     ▼
GEMINI FLASH
     │
     ├───────────────┐
     │               │
     ▼               ▼
LOCATION DATA    GOOGLE MAPS
     │               │
     └───────┬───────┘
             ▼
      LOCAL RESTAURANTS
             │
             ▼
       GEMINI FILTERING
             │
             ▼
   ┌───────────────────────┐
   │ DYNAMIC SUGGESTIONS   │
   │                       │
   │ Italian               │
   │ Spanish               │
   │ US / American         │
   │                       │
   │ ⭐ Rating             │
   │ 💰 Price              │
   │ 📍 Location           │
   └───────────────────────┘
```

This creates a connection between the user's recent context and nearby places that may be relevant to that context.

---

# 🧠 Recent Signal Context

The Profile screen surfaces the **last two signals** associated with the user.

These signals provide recent contextual information to the Profile experience.

Conceptually:

```text id="z5m8jx"
┌─────────────────────────┐
│     RECENT SIGNAL 1     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│     RECENT SIGNAL 2     │
└────────────┬────────────┘
             │
             ▼
        GEMINI FLASH
             │
             ▼
      LOCAL DISCOVERY
```

This allows the restaurant-discovery experience to be connected with the user's most recent application context.

---

# 🗺️ 3. Dynamic 3-Day Trip Planner

![ForgetMeNot AI — 3-Day Trip Planner](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage4-web.png)

The Profile screen also provides a **dynamic 3-day trip planner**.

The planner is designed to help the user plan a short trip to nearby places suggested through the application's Gemini-powered contextual discovery.

The planning concept combines:

* 📍 Nearby places
* 🧠 Gemini suggestions
* 🗺️ Location information
* 🍽️ Restaurants
* 📅 Three-day structure
* ✨ Dynamic recommendations

---

# 🧭 Trip Planning Intelligence

The planner can organize suggested destinations into a three-day journey.

```text id="t4s8cy"
              USER
               │
               ▼
       LOCATION CONTEXT
               │
               ▼
        GEMINI ANALYSIS
               │
               ▼
       NEARBY PLACES
               │
               ▼
       ┌───────┼───────┐
       ▼       ▼       ▼
    DAY 1    DAY 2    DAY 3
       │       │       │
       ▼       ▼       ▼
    PLACES   PLACES   PLACES
       │       │       │
       └───────┼───────┘
               ▼
        3-DAY ITINERARY
```

The trip planner therefore transforms local discovery into a structured short-trip experience.

---

# 📅 Three-Day Planning Structure

The planner is organized around three days.

### 🌅 Day 1

Nearby destinations and activities suggested for the first day.

### 🌆 Day 2

Additional places and experiences selected for the second day.

### 🌄 Day 3

Final destinations and activities for the third day.

The recommendations can dynamically change according to the contextual and location information available to the application.

---

# ✨ Dynamic Planning

The trip planner is intended to be **dynamic**, rather than a static predefined itinerary.

The conceptual flow is:

```text id="8y4j3v"
CURRENT CONTEXT
      +
LOCATION
      +
RECENT SIGNALS
      ↓
 GEMINI ANALYSIS
      ↓
NEARBY PLACES
      ↓
3-DAY PLANNER
      ↓
DYNAMIC ITINERARY
```

This allows the Profile experience to move from:

**“Where should I go?”**

toward:

**“How could I organize a short trip around the places available to me?”**

---

# 💬 4. Talk to the Developer Team

![ForgetMeNot AI — Developer Contact & Sign Out](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage5-web.png)

The Profile screen provides a direct communication option for users who want to contact the **ForgetMeNot AI development team**.

The user can use the available contact functionality to communicate with the development team and **drop an email**.

This creates a direct feedback and communication channel between the application user and the team behind ForgetMeNot AI.

---

# 📧 Email Communication

The Profile contact area provides an option for the user to send an email to the development team.

Possible use cases include:

* 💡 Product feedback
* 🐛 Reporting an application issue
* 💬 General questions
* 🚀 Feature suggestions
* 🧠 Ideas for future improvements
* 📩 Communication with the development team

The communication flow is:

```text id="4p5xv6"
USER
  ↓
TALK TO DEV TEAM
  ↓
DROP AN EMAIL
  ↓
FORGETMENOT AI TEAM
```

---

# 🚪 Sign Out

The Profile screen also provides the user's **Sign Out** functionality.

The user can securely exit their current authenticated application session from the Profile area.

```text id="v4p2sw"
PROFILE
   ↓
SIGN OUT
   ↓
AUTHENTICATED SESSION ENDS
   ↓
LOGIN / ACCESS GATE
```

Sign Out is intentionally located within the Profile/account-management area so that account controls remain centralized.

---

# 🔐 Profile Account Lifecycle

The Profile page therefore brings together identity and account management:

```text id="n2e6fs"
USER PROFILE
     │
     ├── 👤 Profile Image
     │
     ├── 💾 Saved Profile Data
     │
     ├── 💬 Talk to Dev Team
     │
     ├── 📧 Drop an Email
     │
     └── 🚪 Sign Out
```

---

# 🧠 Complete Profile Intelligence Architecture

The Profile screen connects several independent intelligence layers:

```text id="j9s5yr"
                         👤 PROFILE
                             │
            ┌────────────────┼─────────────────┐
            │                │                 │
            ▼                ▼                 ▼
       USER PROFILE    RECENT SIGNALS     TRIP PLANNER
            │                │                 │
            ▼                ▼                 ▼
        FIREBASE        GEMINI FLASH       GEMINI
            │                │                 │
            │                ▼                 ▼
            │          GOOGLE LOCATION    NEARBY PLACES
            │                │                 │
            │                ▼                 ▼
            │          GOOGLE MAPS       3-DAY PLAN
            │                │
            │                ▼
            │         RESTAURANT DISCOVERY
            │                │
            │        ┌───────┼────────┐
            │        ▼       ▼        ▼
            │       🍝      ⭐       💰
            │     Cuisine  Rating    Price
            │
            └──────────────┬──────────────────┐
                           │                  │
                           ▼                  ▼
                    💬 DEV TEAM          🚪 SIGN OUT
```

---

# 📸 Profile Screen Screenshot Set

The Profile Wiki page contains **five representative screenshots** documenting the major Profile capabilities.

| Screenshot       | Profile Function                                                |
| ---------------- | --------------------------------------------------------------- |
| **Screenshot 1** | 👤 User profile + profile image upload and database persistence |
| **Screenshot 2** | 🍽️ Recent signals + Gemini restaurant discovery                |
| **Screenshot 3** | 🍝 Dynamic restaurant / local discovery context                 |
| **Screenshot 4** | 🗺️ Dynamic 3-day trip planner                                  |
| **Screenshot 5** | 💬 Developer email/contact + 🚪 Sign Out                        |

![alt](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage1-web.png)
![alt](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage2-web.png)
![alt](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage3-web.png)
![alt](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage4-web.png)
![alt](https://github.com/Poppenspel-Advies/forget-me-not-mobile-app-ai/blob/main/artifacts/forgetmenot-ai/assets/images/ForgetMeNotAI-ScreenShots/ForgetMeNot-ProfilePage5-web.png)

### Screenshot Assets

```text id="6i8h3k"
../assets/forgetmenot-profile-image.png
../assets/forgetmenot-profile-restaurants.png
../assets/forgetmenot-profile-restaurants-details.png
../assets/forgetmenot-trip-planner.png
../assets/forgetmenot-profile-contact.png
```

---

# 📊 Profile Screen at a Glance

| Capability                   | Function                                               |
| ---------------------------- | ------------------------------------------------------ |
| 👤 **Profile Image**         | User can upload a personal profile image               |
| 💾 **Profile Storage**       | Profile information/image is persisted in the database |
| 🧠 **Recent Signals**        | Displays the user's latest two signals                 |
| ✨ **Gemini Flash**           | Provides AI-powered contextual discovery               |
| 📍 **Google Location**       | Provides location context                              |
| 🗺️ **Google Maps**          | Provides map/location information                      |
| 🍽️ **Restaurant Discovery** | Dynamic nearby restaurant suggestions                  |
| 🇮🇹 **Italian**             | Fine-dining cuisine suggestion category                |
| 🇪🇸 **Spanish**             | Fine-dining cuisine suggestion category                |
| 🇺🇸 **US / American**       | Fine-dining cuisine suggestion category                |
| ⭐ **Stars**                  | Dynamic restaurant rating information                  |
| 💰 **Price**                 | Dynamic restaurant price information                   |
| 🗺️ **Trip Planner**         | Dynamic nearby-place planning                          |
| 📅 **3-Day Planner**         | Organizes a short trip across three days               |
| 💬 **Dev Team**              | Direct communication option                            |
| 📧 **Email**                 | User can contact the team                              |
| 🚪 **Sign Out**              | User can exit the authenticated app session            |

---

# 🌌 Profile Philosophy

The Profile screen is not only an account page.

It brings together:

**Identity → Context → Discovery → Planning → Communication**

The user can maintain their personal profile, see recent contextual signals, discover nearby fine-dining options through Gemini-powered analysis, generate a dynamic three-day nearby trip plan, communicate with the development team, and sign out of the application.

The Profile experience therefore becomes a personal contextual hub within ForgetMeNot AI.

> **Your profile remembers who you are.
> Your signals provide context.
> Gemini helps transform context into discovery.
> Location connects intelligence to the world around you.
> And the Profile keeps you in control.**

### **ForgetMeNot AI™**

## *From Multimodal Perception to Predictive Preparedness.*

### **Predict the Omission. Prepare Before the Ripple.**

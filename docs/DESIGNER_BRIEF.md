# Simmons — Designer Brief

## Overview

Simmons is a fitness community platform inspired by Circle.co and the Supernatural VR community. It combines social community features (posts, comments, reactions, messaging) with fitness-anchored gamification (points from workouts + community engagement, streaks, leaderboards, tier progression). The platform will be web-based with a mobile app to follow.

We need a complete design system/toolkit and UI designs for both the end-user experience and admin interfaces, across web and mobile.

---

## Brand Direction

- **Tone**: Energetic, motivating, inclusive, modern
- **Audience**: Fitness enthusiasts of all levels — from beginners to dedicated athletes
- **Inspiration**: The warmth of the Supernatural VR community (supportive, celebratory) combined with the clean, structured feel of Circle.co
- **Key emotions**: Achievement, belonging, momentum, fun

---

## Platform Summary

### End Users Can:
- Browse and join topic-based community Spaces
- Create rich posts (text, images, video, GIFs, polls) and reference specific workout classes
- Comment on posts with nested threads
- React to posts and comments with emoji (standard + fitness-themed)
- @mention other members
- View member profiles with fitness stats, badges, tier, and activity
- Track their gamification progress (points, tier, streaks, leaderboard rank)
- Search for posts, members, and workout classes
- Receive notifications for mentions, reactions, comments, and milestones
- Send direct messages (1:1 and group)
- Log workout completions and auto-share to the community
- Participate in community fitness challenges

### Admins/Moderators Can:
- Create and manage Spaces (set visibility, descriptions, icons)
- Pin posts, approve/reject content in moderated spaces
- View and act on reported content
- Ban, mute, or warn members
- Manage member roles (promote to moderator)
- View community analytics (active users, post volume, engagement)
- Manage workout references (classes, coaches)
- Create and manage community challenges
- Configure gamification settings (point values, tier thresholds)

---

## Design System Needs

### Color Palette
- Primary brand color + accent colors
- Tier colors: Bronze, Silver, Gold, Platinum, Diamond (used throughout for badges, borders, glows)
- Semantic colors: success, warning, error, info
- Dark mode support (fitness apps trend heavily toward dark themes)

### Typography
- Heading font (bold, energetic)
- Body font (clean, readable)
- Scale: H1-H6, body, caption, overline

### Iconography
- Standard UI icons (nav, actions, notifications)
- Fitness-themed emoji set: fire, muscle/flexed bicep, sweat droplets, heart, clap, trophy, star, lightning bolt, medal, running figure
- Tier icons: Bronze, Silver, Gold, Platinum, Diamond (should feel premium and progressively impressive)
- Badge icons for achievements (first post, streak milestones, PR, challenge completion, etc.)

### Components Needed
- Buttons (primary, secondary, ghost, icon buttons)
- Input fields (text, textarea, search, select)
- Cards (post card, member card, workout card, challenge card, notification card)
- Modals and drawers
- Dropdown menus and popovers
- Tabs and segmented controls
- Avatar component (with tier ring/border color)
- Badge/chip component (tier, tags, categories)
- Toast/snackbar notifications
- Progress bars (streak progress, tier progress, challenge progress)
- Emoji reaction picker
- Rich text editor toolbar

---

## Web App Screens — End User

### 1. Authentication
- **Login page**: Email/password form + OAuth buttons (Google, Facebook, Apple)
- **Registration page**: Email/password + OAuth, then onboarding flow
- **Onboarding flow** (3-4 steps):
  1. Display name + avatar upload
  2. Fitness level selection (Beginner / Intermediate / Advanced)
  3. Interest selection (Cardio, Strength, Yoga, HIIT, Boxing, Meditation, etc.)
  4. Join recommended Spaces

### 2. Main Layout (Authenticated)
- **Left sidebar**: Logo, navigation links (Feed, Spaces list, Leaderboard, Members, Messages, Profile), collapsible on mobile
- **Top header**: Search bar, notification bell (with unread count badge), user avatar dropdown (profile, settings, logout)
- **Main content area**: Center column, responsive
- **Right sidebar** (optional, desktop only): Trending posts, your streak/points summary, active challenges

### 3. Activity Feed (`/feed`)
- Chronological feed of posts from all joined Spaces
- Each post card shows:
  - Author avatar (with tier-colored ring), display name, tier badge, timestamp
  - Space tag (which Space this was posted in)
  - Post content (rich text, images, embedded workout reference)
  - Reaction bar (emoji counts, click to react)
  - Comment count, click to expand
  - Share button
- "Create Post" button/composer at top of feed
- Filter tabs: All / Following / Popular
- Infinite scroll

### 4. Space Detail (`/spaces/:slug`)
- Space header: cover image, icon, name, description, member count, join/leave button
- Post feed filtered to this Space
- Pinned posts section at top
- Space members sidebar (desktop)
- "New Post" composer

### 5. Post Detail (`/posts/:id`)
- Full post content
- Reaction bar with emoji picker
- Comment thread:
  - Top-level comments in chronological order
  - Nested replies (max 2 levels, then "View thread" link)
  - Each comment: avatar, name, tier badge, timestamp, content, reactions, reply button
- Workout reference card (if post references a class): thumbnail, coach name, type, duration, intensity badge

### 6. Post Composer (Modal or Inline)
- Rich text editor (TipTap): bold, italic, lists, headings, links, image upload, video embed, GIF picker
- @mention autocomplete (type `@` to search members)
- Workout reference picker: search/browse classes, select to embed a workout card
- Space selector (which Space to post in)
- Poll creator (optional toggle)
- Post button

### 7. Member Profile (`/members/:username`)
- **Header section**: Cover photo, large avatar (with tier ring), display name, tier badge (Bronze-Diamond with icon), bio, fitness level, member since date
- **Stats bar**: Total points | Fitness points | Community points | Current streak
- **4-week rolling stats widget**: Mini calendar showing workout days, total minutes, workouts completed
- **Badges section**: Grid of earned badge icons with names
- **Tier progress bar**: Visual progress toward next tier (e.g., "2,340 / 5,000 points to Gold")
- **Activity tabs**:
  - Posts: Recent posts by this member
  - Comments: Recent comments
  - Workouts: Recent workout completions
- **Actions**: Follow button, Send Message button

### 8. Member Directory (`/members`)
- Grid/list of member cards
- Each card: avatar (tier ring), name, tier badge, bio excerpt, fitness level, points
- Search bar + filters: name search, tier filter, fitness level filter, interest tags
- Sort by: Recent, Most Points, Longest Streak

### 9. Leaderboard (`/leaderboard`)
- Tab navigation: Weekly | All-Time | Fitness | Community | Streaks
- **Weekly leaderboard**: Top members by points earned this week, countdown timer to weekly reset
- **Podium display**: Top 3 members with large avatars, names, points (1st/2nd/3rd styling)
- **Ranked list below**: Rank #, avatar, name, tier badge, points, change indicator (up/down arrows)
- **Your rank**: Sticky row showing your current position
- Filter by Space (optional)

### 10. Workout Reference Pages
- **Workout card** (used in posts and feeds): Thumbnail, coach avatar + name, workout title, type icon, duration, intensity badge (Low/Med/High color-coded)
- **Workout detail page** (`/workouts/:id`): Full description, coach info, type, duration, intensity, community ratings, related community posts that reference this workout
- **Workout browser** (`/workouts`): Grid of workout cards, filterable by type, coach, intensity, duration

### 11. Notifications (`/notifications` or dropdown)
- Notification list with icons per type:
  - Mention: `@` icon
  - Reaction: emoji icon
  - Comment: speech bubble
  - Follow: person+ icon
  - Badge earned: star icon
  - Streak milestone: fire icon
  - Tier promotion: tier icon with celebration
  - Challenge: trophy icon
- Each notification: icon, actor avatar, message text, timestamp, read/unread state
- Mark all as read button
- Link to relevant content on click

### 12. Direct Messages (`/messages`)
- Conversation list (left panel): avatar, name, last message preview, timestamp, unread badge
- Message thread (right panel): message bubbles, timestamps, typing indicator
- New conversation: member search to start a DM
- Group DM: add multiple members

### 13. Challenges (`/challenges`)
- Active challenges list: title, description, progress bar, participants count, time remaining
- Challenge detail: full rules, leaderboard of participants, your progress
- Join challenge button
- Challenge types: "30 workouts in 30 days", "500 minutes this month", "Try 5 new workout types"

### 14. Settings (`/settings`)
- Profile editing (name, bio, avatar, fitness level, interests)
- Notification preferences (email digest frequency, push notification toggles per type)
- Privacy settings
- Account settings (email, password, connected OAuth accounts)

### 15. Search Results (`/search`)
- Tabs: All | Posts | Members | Workouts
- Results displayed as cards appropriate to type
- Search highlighting in results

---

## Web App Screens — Admin

### 1. Admin Dashboard (`/admin`)
- Key metrics cards: Total members, active members (DAU/MAU), posts today, new members this week
- Activity chart: posts/comments/reactions over time (line chart, last 30 days)
- Recent reports queue count
- Quick links to common admin actions

### 2. Space Management (`/admin/spaces`)
- List of all Spaces with stats (members, posts, activity level)
- Create new Space form: name, slug, description, icon upload, cover upload, visibility (Public/Private/Secret), group assignment
- Edit Space settings
- Reorder Spaces (drag and drop)
- Space groups management

### 3. Content Moderation (`/admin/moderation`)
- **Reported content queue**: List of reported posts/comments with: reporter, reason, content preview, report count, actions (dismiss, remove content, warn user, ban user)
- **Pending approval queue** (for moderated Spaces): Post previews with approve/reject buttons
- Bulk actions

### 4. Member Management (`/admin/members`)
- Member table: avatar, name, email, role, tier, points, join date, last active, status
- Search and filter by role, tier, status (active/banned/muted)
- Actions per member: view profile, change role, mute, ban, send message
- Bulk role assignment

### 5. Workout Management (`/admin/workouts`)
- CRUD for workout references: title, description, coach, type, duration, intensity, thumbnail
- Coach management: create/edit coach profiles (name, avatar, bio)
- Workout categories management

### 6. Gamification Settings (`/admin/gamification`)
- Point values configuration table (points per action — adjustable)
- Tier thresholds editor (points required per tier — adjustable)
- Badge management: create/edit badges (name, icon, description, auto-award criteria)
- View point transaction log

### 7. Challenge Management (`/admin/challenges`)
- Create challenge: title, description, type, goal metric, duration, start/end dates
- Active/upcoming/completed challenge tabs
- Challenge participant list and progress

### 8. Analytics (`/admin/analytics`)
- Member growth chart (new members over time)
- Engagement metrics: DAU/MAU ratio, posts per day, comments per day, reactions per day
- Top Spaces by activity
- Top members by engagement
- Retention curve
- Tier distribution pie chart
- Streak distribution chart

---

## Mobile App Screens — End User

The mobile app mirrors the web experience with mobile-native patterns. Key differences from web:

### Navigation
- **Bottom tab bar** (5 tabs): Feed, Spaces, Leaderboard, Messages, Profile
- **Top bar**: Logo/title, search icon, notification bell

### 1. Feed (Home Tab)
- Same as web feed but optimized for vertical scroll
- Pull-to-refresh
- Floating action button (FAB) for new post
- Post cards: slightly condensed layout, full-width images

### 2. Spaces Tab
- Space list with icons, names, unread indicator
- Tap to enter Space → post feed within Space
- Horizontal scroll for Space groups at top

### 3. Post Detail
- Full-screen post view
- Bottom sheet for comment composer
- Emoji reaction bar: horizontal scroll of emoji, long-press for picker
- Workout reference card: tappable to view workout detail

### 4. Post Composer
- Full-screen editor
- Toolbar at bottom: image, GIF, poll, workout reference, @mention
- Rich text formatting via toolbar buttons
- Space selector at top

### 5. Profile
- Same sections as web, vertically stacked
- Tier progress bar prominent at top
- Swipeable tabs for Posts / Comments / Workouts
- 4-week stats widget as a horizontal scrollable card

### 6. Leaderboard Tab
- Swipeable tabs: Weekly | All-Time | Fitness | Community | Streaks
- Podium top-3 hero section
- Scrollable ranked list below
- Your rank pinned at bottom of screen

### 7. Notifications
- Accessible from bell icon in top bar
- Grouped by day
- Swipe actions: mark read, dismiss

### 8. Messages
- Conversation list → tap into thread
- Message bubbles, timestamp grouping
- Quick reply from notification

### 9. Workout Reference
- Workout cards in a grid or list
- Filters as horizontal pill buttons (type, intensity)
- Workout detail as full-screen sheet

### 10. Challenges
- Accessible from Feed or dedicated section
- Challenge cards with progress rings
- Join/track from mobile

### 11. Search
- Full-screen search with recent searches
- Real-time results as you type
- Result tabs: Posts, Members, Workouts

---

## Mobile App — Admin (Lightweight)

A simplified admin experience for mobile (not full admin panel):

- **Moderation alerts**: Push notification for new reports, quick approve/reject
- **Reported content review**: Swipe to dismiss or take action
- **Quick member actions**: Search member, view profile, mute/ban
- **Dashboard glance**: Key metrics (new members, posts today, active reports)
- Full admin features remain web-only

---

## Key Interaction Patterns

### Emoji Reactions
- **Web**: Hover to see reaction bar under post/comment. Click an emoji to toggle your reaction. Click `+` to open full emoji picker (standard + fitness emoji). Reaction counts show as pills below content (e.g., "fire x5, muscle x3").
- **Mobile**: Tap reaction bar to toggle. Long-press to open emoji picker. Reactions display as compact pills.

### Workout Reference Embedding
- In post composer, click/tap the "workout" icon in toolbar
- Search/browse modal appears with workout cards
- Select a workout → embedded as a rich card in the post
- Card shows: thumbnail, title, coach, type icon, duration, intensity color
- Tappable to view full workout detail

### Tier Progression
- Avatar always shows tier-colored ring (Bronze=brown, Silver=silver, Gold=gold, Platinum=blue-white, Diamond=cyan/sparkle)
- Tier badge icon appears next to display name everywhere (posts, comments, profiles, leaderboard, directory)
- Tier promotion triggers a celebration notification + optional auto-post
- Profile shows visual progress bar toward next tier

### Streak Visualization
- Fire icon with streak count displayed on profile and in sidebar
- Streak calendar: mini calendar with highlighted workout days
- Streak milestones (7, 30, 60, 90, 180, 365 days) trigger badge awards
- Streak at risk: visual warning if close to losing streak (e.g., "Work out today to keep your 14-day streak!")

### Notifications
- Bell icon with red unread count badge
- Desktop: dropdown panel from bell
- Mobile: full-screen notification list
- Real-time updates (new notifications appear without refresh)

---

## Content Types in Community

These are the kinds of content that thrive in the Supernatural VR Facebook community and should be first-class in Simmons:

1. **Workout Completion Posts**: "Just finished [Workout Name] with [Coach]! [stats] [emoji]" — auto-generated or manual
2. **Milestone Celebrations**: "Hit my 100th workout!" / "30-day streak!" / "Reached Gold tier!"
3. **Motivation Posts**: Before/after stories, "Why I started", accountability posts
4. **Coach Discussions**: "Love [Coach]'s new class!", coach appreciation, favorite class recommendations
5. **Tips & Advice**: Workout tips, form guidance, recovery advice, nutrition
6. **Challenge Updates**: Progress on active challenges, encouraging others
7. **New Class Reactions**: Discussing newly released workout classes
8. **Questions**: "Which workout is best for...?", beginner questions, equipment questions
9. **Polls**: "Favorite workout type?", "Morning or evening workouts?", "Best coach for HIIT?"

The post composer and Space organization should make all of these content types feel natural to create.

---

## Responsive Breakpoints

| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile | < 640px | Single column, bottom nav, no sidebars |
| Tablet | 640-1024px | Single column with collapsible sidebar |
| Desktop | 1024-1280px | Two columns (sidebar + content) |
| Wide | > 1280px | Three columns (sidebar + content + right rail) |

---

## Deliverables Requested from Designer

1. **Design system / UI kit** (Figma or similar):
   - Color palette (light + dark mode)
   - Typography scale
   - Icon set (including fitness emoji and tier icons)
   - All component designs listed above
   - Badge designs for achievements

2. **Web app mockups** — all end-user screens listed above

3. **Web admin mockups** — all admin screens listed above

4. **Mobile app mockups** — all mobile screens listed above (iOS-first, Android to follow same patterns)

5. **Interaction prototypes** for key flows:
   - Post creation with workout reference embedding
   - Emoji reaction interaction
   - Tier promotion celebration
   - Onboarding flow
   - Leaderboard weekly reset transition

6. **Asset exports**:
   - Tier badge SVGs (Bronze through Diamond)
   - Achievement badge SVGs
   - Fitness emoji SVGs
   - App icon and splash screen

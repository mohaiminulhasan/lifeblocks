# Intentional Living App — Flutter MVP Specification

## Product Vision

Build a minimalist mobile app that helps users visualize their remaining time in a motivating and reflective way.

The app should feel:
- calm
- thoughtful
- modern
- emotionally impactful
- motivating instead of depressing

Avoid horror/death aesthetics.

The emotional positioning is:
> "Use your time intentionally."

---

# MVP Goal

The MVP should validate whether users:
1. find the visualization emotionally compelling
2. return to the app repeatedly
3. are willing to pay $0.99/month
4. share screenshots/social cards

The MVP should be extremely lightweight.

---

# Core Features

## 1. User Onboarding

### Required Inputs

Collect:
- birth date
- gender (optional)
- country
- smoking status
- exercise frequency
- sleep quality
- alcohol consumption
- stress level
- height + weight (optional)

Keep onboarding under 2 minutes.

Use sliders/selectors instead of forms where possible.

---

# 2. Life Expectancy Estimation

Create a simple estimation engine.

Do NOT overcomplicate this.

Use:
- average lifespan by country
- simple modifiers based on habits

Example:
- smoker: -8 years
- regular exercise: +3 years
- poor sleep: -2 years

This does NOT need medical accuracy.

Important:
Display a disclaimer:
> "This estimate is for reflection and entertainment only."

---

# 3. Main Visualization — Life Grid

This is the core feature.

## Layout

Display life as a grid of small squares.

Each square = 1 week.

Example:
- 90 years × 52 weeks
- ~4680 total squares

## Visual States

### Past Weeks
- dark/filled/crossed out

### Current Week
- highlighted/accented

### Future Weeks
- outlined/light

### Optional Future Enhancement
- healthy years in green
- uncertain years faded

---

# 4. Key Stats Section

Display:
- estimated lifespan
- weeks lived
- weeks remaining
- percentage of life completed
- estimated remaining weekends
- estimated remaining summers

Example copy:
- "You have likely experienced 34% of your life."
- "You may have ~2,300 weeks remaining."

Keep tone reflective and calm.

---

# 5. Reflection Prompt

Once per day or week, show a short reflective question.

Examples:
- "What mattered most today?"
- "What are you postponing unnecessarily?"
- "Who should you spend more time with?"

MVP only needs:
- static prompt list
- random selection

No journaling required yet.

---

# 6. Shareable Screenshot Card

This is important for virality.

Allow users to generate a clean share card.

Example:
- life grid preview
- percentage of life completed
- remaining weeks
- motivational line

Example text:
> "Time is finite. Use it intentionally."

Export as image.

---

# 7. Subscription

Pricing:
- $0.99/month

Use:
- RevenueCat
- Apple App Store subscriptions
- Google Play subscriptions

## Free Tier

Allow:
- onboarding
- basic life grid
- basic stats

## Premium Features

Lock:
- detailed insights
- additional calendar modes
- reflection history
- future simulator
- advanced stats
- custom themes
- share card customization

---

# Technical Requirements

## Framework

Use Flutter.

Target:
- iOS
- Android

---

# Suggested Architecture

## State Management

Recommended:
- Riverpod

Alternative:
- Bloc

---

# Recommended Packages

## UI
- flutter_riverpod
- go_router
- google_fonts
- fl_chart

## Utilities
- intl
- shared_preferences
- freezed
- json_serializable

## Subscription
- purchases_flutter (RevenueCat)

## Sharing
- screenshot
- share_plus

---

# Data Storage

MVP can use:
- local storage only

No backend required initially.

Use SharedPreferences or Hive.

---

# Suggested Screens

## 1. Splash Screen
Minimal branding.

---

## 2. Onboarding Flow
Multi-step onboarding.

Keep visually smooth and fast.

---

## 3. Home Screen
Contains:
- life grid
- main stats
- reflection prompt
- upgrade button

This is the most important screen.

---

## 4. Premium Screen
Explain benefits.

Simple paywall.

---

## 5. Settings
Allow:
- edit birthday
- recalculate estimate
- theme toggle
- manage subscription

---

# Design Direction

## Style

Use:
- dark mode by default
- minimalist design
- soft typography
- subtle animations
- clean spacing

Avoid:
- scary visuals
- skulls
- aggressive red colors
- "death clock" aesthetics

The feeling should resemble:
- Calm
- Headspace
- Apple Health
- Stoic mindfulness

---

# Color Suggestions

## Dark Theme
Background:
- near black

Accent:
- muted green
- soft blue
- warm white

Past weeks:
- muted gray

Current week:
- bright accent

Future weeks:
- outlined gray

---

# Animation Ideas

Keep subtle.

Examples:
- fade-in onboarding
- animated counting stats
- smooth grid rendering
- tap highlight effects

Do NOT overanimate.

---

# App Copy Guidelines

Tone should be:
- thoughtful
- calm
- reflective
- encouraging

Avoid:
- fear
- doom
- guilt

Bad:
> "You are running out of time."

Good:
> "Your time is valuable."

---

# Future Features (NOT MVP)

Do not build these initially.

Potential future roadmap:
- AI insights
- relationship time estimates
- healthy years analysis
- habit impact simulator
- Apple Health integration
- wearable integration
- journaling
- widgets
- lock screen widgets
- social sharing templates
- bucket list tracking
- reminders
- streaks
- future regret forecasts

---

# Most Important MVP Priorities

The app succeeds if:
1. the life grid feels emotionally impactful
2. users instantly understand the concept
3. the design feels premium
4. users share screenshots
5. users return weekly

Do not overbuild.

The visual experience is more important than complex longevity calculations.

---

# Suggested App Names

Possible names:
- Weeks
- Finite
- Memento
- TimeLeft
- Intentional
- Lifeblocks
- Remaining
- Lifeline
- Margin
- Today
- Weeks Ahead

Check trademark/app store availability before launch.

---

# Suggested Initial Launch Plan

## Phase 1
- Build MVP
- Test internally
- Collect feedback

## Phase 2
- Launch on TestFlight
- Post on Reddit
- Post TikTok demos
- Share screenshots

## Phase 3
- Add retention features
- Improve personalization
- Add widgets

---

# Final Guidance For Development Agent

Focus on:
- simplicity
- emotional impact
- smooth UX
- beautiful visualization

Do NOT spend excessive time on:
- perfect lifespan science
- backend architecture
- social systems
- complex gamification

The MVP should feel elegant, fast, and emotionally memorable.


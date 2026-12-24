---
title: "AI-Native House Manager App (Next.js + Supabase)"
date: 2026-06-15
updated: 2026-12-24
description: "An AI-native household management app for busy parents that brings calendar, email, tasks, and utilities into one place, with answers on screen or through Claude and Gemini via MCP."
link: ""
linkedin: ""
post: ""
image: "/assets/projects/house-manager-dashboard.png"
imagePosition: "top"
imageResponsive: true
imageAlt: "House Manager dashboard for a sample family. Cards show seven items needing attention, one schedule conflict, and three things waiting for review, above a seven-day schedule and a list of tasks grouped by person."
imageCaption: "The Dashboard: what needs attention, what conflicts, and what's next. All images use sample data."
gallery:
  - src: "/assets/projects/house-manager-weekly-digest.png"
    alt: "Weekly Digest for October 20 to 24 with sections for a no-school day, a vendor visit, a dentist and soccer conflict, tasks to do, and event reminders, followed by a preview of the week after."
    caption: "The Weekly Digest: the days ahead, plus a look at the week after."
  - src: "/assets/projects/house-manager-calendar.png"
    alt: "Week view of the family calendar with events color-coded by category and labeled by person. A dentist appointment and soccer practice overlap on Thursday afternoon."
    caption: "The Calendar: one color-coded view of the family's week, synced with Google Calendar."
  - src: "/assets/projects/house-manager-utilities.png"
    alt: "Utilities page showing a written analysis of a lower energy bill, a breakdown of electric cost into usage and price, and a chart of electric cost and usage over 24 months."
    caption: "Utilities: what changed on the electric bill, split into usage and price."
featured: true
tags: ["Next.js", "TypeScript", "Supabase", "PostgreSQL", "Claude API", "MCP", "Tailwind CSS", "Vercel", "AI"]
---

House Manager is an AI-native app that helps busy parents run a household, on screen or by asking Claude or Gemini. It brings the family's calendar, email, tasks, health visits, home and car maintenance, and utilities into one place, then shows what needs attention. It also works headless: through MCP, Claude and Gemini answer questions from the same household data, with no need to open the app.

**What House Manager does today:**

- **Dashboard:** shows what needs attention, schedule conflicts, items waiting for review, and the next seven days
- **Calendar:** syncs both ways with Google Calendar, and also brings in school calendars, team schedules from third-party apps, and activity schedules
- **Schedule conflicts:** code, not an AI model, finds overlapping events for the same person, back-to-back events in different places, and events that fall during a trip
- **Email triage:** works through Gmail integration, and Claude reads only the senders a household opts in, plus any single email someone chooses to triage. It summarizes, pulls out key details, presents events and tasks to create, and can draft replies
- **Weekly Digest:** weekly cron updates key items to know about for the next week, with a higher-level summary of the week after. Items of note include days off school, vendor visits, conflicts, and tasks. Runs every Sunday evening and on demand
- **Claude and Gemini connection:** through MCP, an open standard for connecting AI assistants to outside data and tools, either assistant can answer questions from the household's own data, manage tasks, and book health appointments
- **Utilities analysis:** code compares each bill with the same period last year and splits electric and gas cost changes into usage and price. Claude then explains the result in a few sentences
- **Family records:** health visits, activities, pets, cars, home maintenance, and vendors each keep their own history and upcoming dates. When a health visit is overdue or coming due but not on the calendar, the app shows a reminder to book it, based on the last visit and how often that visit should happen
- **Human in the loop:** email replies stay drafts until someone sends them. When an assistant books an appointment, it shows a preview and asks for a yes before saving

**How it's built:**

- **Family context:** household details are assembled from the database and given to Claude, so its output reflects who is in the family
- **Skill files:** rules for email triage, calendar classification, and the digest live in versioned text files, so they can be improved without changing application code
- **AI cost tracking:** tokens, response time, and prompt version are logged for the app's AI calls, with a usage page that shows cost
- **Release process:** automated tests run before every push, with separate staging and production databases

**Tech stack:** Next.js 16 (App Router), React 19, TypeScript, Supabase/Postgres, Claude API, Vercel AI Gateway, MCP, Google Calendar and Gmail APIs, Tailwind CSS, shadcn/ui, Recharts, FullCalendar, deployed on Vercel. The app's Claude API calls run server-side.

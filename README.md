# Simple Pom

When I come back to a task after lunch, I want to know how much time I’ve already spent on it. I built Simple Pom so I can pick a task, start a focus timer and see each completed session in **Today**.

[Try Simple Pom](https://simple-pom.vercel.app/) · [View the project in my portfolio](https://ryan-moszynski.vercel.app/#work/simple-pom)

![Simple Pom showing the focus timer and task list in its Spotlight theme](media/simple-pom-spotlight.jpg)

## Keeping time when the tab is in the background

Browsers can slow down timer callbacks in background tabs. Counting one second per callback would let the timer drift while I’m doing the work I set out to do.

Simple Pom saves the scheduled end time. If I start a 25-minute session at 9:00 and come back at 9:18, the app compares the clock with the 9:25 deadline and shows seven minutes remaining.

## Where the work goes

I built the interface in React and store tasks, timer state and session history in the browser’s IndexedDB database. You can refresh the page and pick up where you left off without signing in. Each browser keeps its own history, so a session on a laptop won’t appear on a phone.

If another tab saves first, Simple Pom warns me when I try to save and keeps me from overwriting that work. I can download a backup of my unsaved changes before I reload.

## Try a focus session

Add a task, start a focus session and switch tabs. Return a few minutes later and refresh the page. Check the countdown, then let the timer finish and look for your task in **Today**.

## Switch tasks in Track

Choose **Track**, type “Review launch notes” and press **Start**. Let the timer run, then pause it and reload the page. Choose **Resume**, type “Prepare slides” and press **Enter** to switch tasks.

After a few seconds, choose **Stop & save**. You’ll see both tasks in **Today**, with the pause left out of your time on the launch notes.

*Technical overview. Source code is private.*

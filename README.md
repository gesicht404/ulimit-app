<div align="center">

<img src="docs/screenshots/splash-light.png" width="240" alt="ulimit splash screen: a yellow comic star with a big U on a red background">

# ulimit

**Screen time, on your terms.**

See where your phone time goes, set limits you choose yourself, and get a nudge at the right moment.<br>
For Android, in a comic-book look. No account, no server.

[**Download the APK**](../../releases/latest) · [How to install](#install)

</div>

## See your day at a glance

<p align="center">
  <img src="docs/screenshots/today-light.png" width="250" alt="Today screen: 3h 42m of a 4h goal, 87 pickups, a chart by hour and top apps">
  <img src="docs/screenshots/insights-light.png" width="250" alt="Insights screen: a week of screen time, streak and limits kept">
  <img src="docs/screenshots/history-light.png" width="250" alt="History screen: a calendar with each day marked within or over the goal">
</p>

- **Today:** your total against your daily goal, how often you pick up your phone, and your top apps, each with its own icon in a comic frame.
- **Insights:** your week by day, your streak, limits kept, and how your time was split.
- **What works for you:** which kinds of reminders got you to stop, with an idea for an app when there is one. Open it from Insights.
- **Notifications:** tap the bell on Today, Insights or Limits for what stood out, such as "61% of your TikTok time was after 10 PM", and the reminders you got.
- **History:** a calendar that shows which days stayed within your goal. Tap any day, in any month, to see its apps, pickups and hours.

## Set limits that work for you

<p align="center">
  <img src="docs/screenshots/limits-light.png" width="250" alt="Limits screen: limits for TikTok, YouTube, Facebook and Instagram, and when each app is available again">
  <img src="docs/screenshots/group-light.png" width="250" alt="Social group: 2h 56m today, a limit of 1h 30m for each app, and how close each app is to it">
</p>

<p align="center">
  <img src="docs/screenshots/pause-limit-light.png" width="250" alt="Pause screen: time for a break, available again at 6 AM, with buttons to close TikTok or take 5 more minutes">
  <img src="docs/screenshots/pause-intention-light.png" width="250" alt="A question before opening TikTok: what are you here for?">
</p>

- **Daily limits** for one app or a whole group, with a warning before you get there.
- **Groups** such as Social or Games: see every app in one, set one limit for all of them, and add apps in one go.
- **You choose what happens at the limit:** a quiet notification, a nudge, a pause screen, or a strict block until the app is available again.
- **You choose when it's available again:** every day at a time you pick, or after a wait such as 3 hours.
- **"What are you here for?"** asks before you open an app you picked, then times that visit.
- **Schedules** for bedtime, work or class.

## Stay focused, keep your streak

<p align="center">
  <img src="docs/screenshots/focus-run-light.png" width="250" alt="Focus session: 19 minutes left of 25, with TikTok and YouTube paused">
  <img src="docs/screenshots/goals-light.png" width="250" alt="Goals screen: weekly goals, a 6-day streak and badges">
  <img src="docs/screenshots/today-dark.png" width="250" alt="Today screen in the dark theme">
</p>

- **Focus sessions** pause the apps that distract you.
- **Goals, streaks and 16 badges** for the days you keep to your plan. Badges you earn are yours to keep.
- **Break reminders** after a long stretch, and a daily cap so reminders never pile up.
- **Home screen widgets**, and light and dark themes.

<sub>Screenshots show sample data.</sub>

## Everything it does

**Know your habits**
- Time, opens and longest session for every app, by day, week or month
- Pickups, and the hours you use your phone most
- Trends, and a split of your time by group
- App tags: mark apps as drain, neutral or productive, and see how your time splits
- Sleep view: your last use before sleep, your first use after it, and your phone-free hours

**Limits and blocking**
- Daily limits per app or per group. In a group, each app gets its own minutes
- Early warning, normally at 80%
- Four styles at the limit: quiet, nudge, pause screen or strict
- Available again at a set time each day (12 AM unless you change it), or 30 minutes to 24 hours after you reach the limit
- "5 more minutes" on the pause screen, once until the limit starts over
- Notification muting for apps that are blocked. Calls and alarms always get through
- Schedules that block apps or only remind you
- Alternatives: the pause screen suggests something you'd rather do, such as a walk
- Bonus time: earn extra minutes through focus sessions and productive apps

**Reminders that respect you**
- Break reminders after long use
- New insights, together around 6 PM, often with a button to act on them. You can turn them off
- A daily summary in the evening
- A daily maximum, with a wait between reminders
- Quiet hours, and silence during calls, navigation and Do Not Disturb
- A list of apps that never get warnings or break reminders
- Notes on unusual days, and at hours when you tend to stay long
- What works for you: how often each kind of reminder got you to stop, and changes you can make with a tap

**Focus and motivation**
- Focus sessions with a timer, with an optional strict mode that has no skip
- Goals, streaks and 16 badges, such as Weekend hero, Time saver and Sleep guard
- Four widgets: Today, App limit, Focus and Glance

**Your data**
- Export and import everything as a database file or JSON
- Automatic backups to a folder you pick, every 1 to 14 days
- A safety copy before every import, so you can undo it
- SQL console, for asking your own questions of your data

## Your data stays on your phone

ulimit sees which app is open and for how long. It never reads your screen, your messages or what you type.
Everything is kept in one file on your phone, and you can export it or back it up whenever you like.

## Install

You need a phone with **Android 10 or newer**.

1. On your phone, [download the latest APK](../../releases/latest).
2. Open the file. If Android asks, allow your browser or file manager to install unknown apps.
3. Tap **Install**, then open ulimit.
4. Follow the setup. It takes you to each permission:

| Permission | Why ulimit asks |
|---|---|
| Notifications | To warn you near a limit and remind you to take breaks |
| Usage access | To measure time per app. Nothing can be measured without it |
| Display over other apps | To show the pause screen. Skip it to get notifications only |
| Notification access (optional, in Settings later) | To mute notifications from blocked apps. ulimit never sees the text |

5. Pick your first limits, and you're set.

**Updating?** Install the new APK over the old one. Your data stays.

### If something isn't working

- **A permission switch is greyed out:** open your phone's Settings → Apps → ulimit → ⋮ → **Allow restricted settings**, then try again.
- **Reminders stop arriving:** some phones close apps in the background. Set ulimit's battery use to **Unrestricted**.
- **Changing phones:** export a backup in ulimit's Settings first, then import it on the new phone. Uninstalling the app deletes its data.

There is a full guide inside the app, under **Settings → Help**.

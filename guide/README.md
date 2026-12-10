# Dovetail guide

Dovetail fits your tasks around your calendar. You say what needs doing and roughly how long it takes; Dovetail reads
your Google or Outlook calendar and finds the time. When a meeting moves or a task runs over, the plan is made again.

There are two apps, and they share one plan:

- **Windows** is where you set things up and see the whole week. [Windows guide](windows.md)
- **iPhone** is for the day itself: what you are doing now, what comes next, and reminders. [iPhone guide](iphone.md)

Also here: [how Dovetail plans](scheduling.md) and the [Windows keyboard shortcuts](shortcuts.md).

## Getting in

Dovetail is in a closed beta. You need an invitation, which is for one email address: sign in with that address.

### 1. Install

**Windows.** Download `DovetailApp-win-Setup.exe` from the
[latest release](https://github.com/rasimon22/dovetail-releases/releases/latest) and run it. (On an ARM computer, take
`DovetailApp-win-arm64-Setup.exe`.) The installer is not signed yet, so Windows shows "Windows protected your PC":
choose **More info**, then **Run anyway**. It installs for you alone, needs no administrator rights, and keeps itself
up to date.

**iPhone.** Install Apple's **TestFlight** app from the App Store. Then open the TestFlight link from your invitation
on the phone and tap **Install**. Updates arrive through TestFlight.

### 2. Sign in

Open Dovetail and choose **Sign in with Google** or **Sign in with Microsoft**, whichever your invited address belongs
to. Sign-in finishes in your browser.

- **Google says it "hasn't verified this app".** This is expected during the beta. Choose **Advanced**, then
  **Go to Dovetail**.
- **Tick every permission you are offered.** Dovetail needs your calendar to plan around it. Contacts and mail headers
  (who you write to, never what you write) are only used to suggest guests when you make an event.
- **"This account isn't in the Dovetail beta yet."** You signed in with an address other than the one that was
  invited. Try again with the invited one, or ask for an invitation to this one.

Once you are in, you can connect more accounts (a work Outlook next to a personal Gmail, say) from Settings on Windows.
Any of them then signs you in.

### 3. First five minutes

1. On Windows, open **Settings** (the person button, or `Space a`) and check **Account and calendars**: tick the
   calendars Dovetail should plan around.
2. Look at **Schedules**: these are the hours tasks may be placed in. Change "Work" to the hours you keep.
3. Add a task. Press `Alt+Space` anywhere in Windows and type `Write report 2h by Friday`, then Enter.
4. Watch it land in your week. Add a few more, with deadlines, and see them arranged around your meetings.
5. On your phone, open Dovetail when it is time to work, and tap **Start**.

## If something goes wrong

- The plan looks out of date: on Windows, Settings → Account and calendars → **Sync now**.
- An account shows "Dovetail lost access": connect it again from the same place.
- Anything else: reply to your invitation message.

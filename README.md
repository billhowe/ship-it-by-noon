# Your app on real data

Build a working web app on 5,500 real Airbnb listings (photos, prices, reviews, neighborhoods).
You bring the idea. An AI agent writes the code. Everything runs in your browser: nothing to install, no VPN.

## 1. Open it (2 minutes)

1. **One person per team** clicks the green **Use this template** button at the upper right of this page, then **Create a new repository**. This makes your own copy of this starter for your group. Give it a name, make it **Public** (it goes on your resume), and click **Create repository**.
2. That person adds teammates: on the new repository, **Settings > Collaborators > Add people**, using each teammate's GitHub username. Teammates accept the invitation from their email or github.com/notifications.
3. **Everyone**, on the team repository: green **Code** button > **Codespaces** tab > **Create codespace**. VS Code opens in your browser. Wait until the terminal at the bottom finishes `npm install`. Each person gets their own codespace and works there.

Teammate not here yet? Start your own copy the same way (step 1) so you can do today's check-in; you can move your work to the team repository later.

**Working together:** each codespace is your own workspace. To share work, use **Source Control** (left bar): **Commit**, then **Sync Changes**. Sync before you start and after every feature. Split work by feature, so two people don't edit the same lines at once.

## 2. Connect (2 minutes)

1. In the file list, right-click `.env.example`, **Copy**, **Paste**, and rename the copy to `.env`.
2. In `.env`, replace `PASSWORD` with the class password (Canvas, Course Schedule page), and put your team after `TEAM=` (for example `team07`). Save.
3. In the terminal, run `npm run check`. Green **Connected** means you're ready. Red? Paste the message into the chat panel (step 3) and ask why.

## 3. Step 1: the base app (10 minutes)

Open the chat panel: press **Ctrl+Alt+I** (Mac: **Ctrl+Cmd+I**), or use the menu **☰ (top left) > View > Chat**. A box that says **Chat with Copilot** opens on the right side. If it asks you to sign in or enable Copilot, accept. Paste the prompt below into that box and press Enter. Copilot will create files and ask to run commands: click **Allow** or **Keep**. (If it only answers in text and changes no files, click the name next to the robot icon under the box and pick the option that edits files, such as Agent.)

> Look at a few real documents in sample_airbnb.listingsAndReviews first. Then build my app's first page: a search box for city or neighborhood, and the matching listings as cards with photo, name, price per night and rating. Start the server and tell me how to open it.

A browser tab opens with your app (or open the **Ports** tab and click the globe next to 3000).
**Screenshot it: that's your Check-in.**

## 4. Step 2: pick your user, add two features

Decide who your app is for, then ask the agent for two features that person would want. At least one must **save** something.
Ideas: a budget traveler (price filters, a saved trip list), a host (compare my price to similar places), a reporter (which neighborhoods have the most listings), a group trip planner (vote on places).

## 5. Step 3: one database challenge

Pick one and show it working:
- **Fast search.** Add an index that your search uses. Show documents examined before and after (Atlas or `explain()`).
- **No double booking.** Let users book nights. Two people booking the same night at the same time must not both succeed.
- **A dashboard.** A chart page fed by an aggregation pipeline the database runs (not a loop in JavaScript).

## Tips

- One feature at a time. When something breaks, paste the error into the chat.
- When a number looks wrong, ask the agent which query produced it, then check it yourself.
- Save and share often: **Source Control** (left bar) > message > **Commit** > **Sync Changes**.
- Replace this README's top with your app's name, a one-line pitch, a screenshot, and your video link. That's your portfolio page.

# StayFinder (example app)

**Great stays under your budget.** Search 5,500 real Airbnb listings by city or neighborhood, set a max price, save favorites to a trip list, and book a night. The database guarantees that two guests can never book the same night.

- **User:** a budget traveler
- **Features:** price filter and sorting; a saved trip list (writes to the database)
- **Database challenge:** no double booking. A unique index on (listing, night) makes MongoDB refuse the second booking, even when two people click at the same instant. Try the "Two guests click Book at the same moment" button.
- **Built with:** GitHub Copilot (Agent mode), Node + Express, MongoDB Atlas

This is the example for INFO 430 Milestone 5. The starter you build from is on the `final-app` branch. The rest of this README is the starter's.

---

# Your app on real data

Build a working web app on 5,500 real Airbnb listings (photos, prices, reviews, neighborhoods).
You bring the idea. An AI agent writes the code. Everything runs in your browser: nothing to install, no VPN.

## 1. Open it (2 minutes)

One teammate: click **Use this template > Create a new repository**. Make it **Public** (it goes on your resume). Then **Settings > Collaborators** and add your teammates.

Everyone: on your team's repository, click **Code > Codespaces > Create codespace on main**. VS Code opens in your browser. Wait until the terminal at the bottom finishes `npm install`.

## 2. Connect (2 minutes)

1. In the file list, right-click `.env.example`, **Copy**, **Paste**, and rename the copy to `.env`.
2. In `.env`, replace `PASSWORD` with the class password (Canvas, Course Schedule page), and put your team after `TEAM=` (for example `team07`). Save.
3. In the terminal, run `npm run check`. Green **Connected** means you're ready. Red? Paste the message into Copilot Chat and ask why.

## 3. Step 1: the base app (10 minutes)

Open **Copilot Chat** (chat icon at the top), set the mode to **Agent**, and paste:

> Look at a few real documents in sample_airbnb.listingsAndReviews first. Then build my app's first page: a search box for city or neighborhood, and the matching listings as cards with photo, name, price per night and rating. Start the server and tell me how to open it.

Click **Allow** / **Keep** when it asks. A browser tab opens with your app (or open the **Ports** tab and click the globe next to 3000).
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
- Save often: **Source Control** (left bar) > message > **Commit** > **Sync Changes**.
- Replace this README's top with your app's name, a one-line pitch, a screenshot, and your video link. That's your portfolio page.

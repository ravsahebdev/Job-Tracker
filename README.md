# TrackWell - Job Application Tracker

This is my submission for the Mini Hackathon. Basically it's a job application
tracker - a board where I can see where I've applied, what stage each
application is at, and where I forgot to follow up (which happens a lot).

## Why I built this project

Redux Toolkit hadn't been taught in our class yet, so the idea behind the
hackathon was to build something on your own using what you already know -
JS, DOM, React, Context API, React Router, Forms, Git/GitHub - without
following a tutorial, just by reading the docs. (I added Redux later on my
own, explained below.)

And since I'm actually applying to jobs right now and kept forgetting who I'd
talked to and which round I was in, instead of building yet another todo-list
clone, I built something that would actually be useful to me.

## Things I had to figure out on my own

Some things weren't properly covered in class, so I had to read the docs or
just learn by trying things out:

- **Context API** - I knew the basic idea (not having to pass props down 10
  levels), but I didn't know how to put functions like add/edit/delete inside
  the provider, not just plain state. I read the useContext docs again and
  looked at some examples. At one point I put everything (app data + theme)
  into a single context and it got really messy, so I split it into two
  separate contexts - one for applications, one just for dark/light mode.
- **useParams (from react-router)** - the edit page needs to know from the
  URL which application to open (`/edit/:id`). We'd only done basic routes in
  class, not this, so I had to check the docs to actually understand what
  useParams does.
- **localStorage** - this wasn't covered in class at all. I wanted data to
  survive a refresh, but there wasn't time to build a backend for the
  hackathon, so I looked up localStorage.setItem/getItem and added it inside
  a useEffect that saves whenever the state changes.
- **The follow-up feature** (the ⏰ badge) - this was my own idea because the
  basic version felt too boring. Whenever something is updated, I save a
  timestamp (lastUpdated), and then when the page renders I calculate "how
  many days has it been" instead of keeping a separate isStale flag, which
  could sometimes end up wrong.
- **Redux Toolkit** - I added this after the submission because my friends
  were using it in their projects and I wanted to try it myself to see how
  different it actually is from Context. The whole app still runs on Context
  even now, only the applications data (which is read/written from the most
  places - the board, add form, edit form) was moved to Redux. I created a
  slice with createSlice, a store with configureStore, and used
  store.subscribe() to save to localStorage (instead of useEffect, since you
  can't use hooks inside a redux store). I didn't add anything like
  thunks/middleware since everything is synchronous, so there was no need.
- **Pin/star feature** - like the follow-up feature, this was also my own
  idea. Sometimes one company feels the most important (like a dream company
  or a really good offer) and it would end up buried somewhere down the
  column among the other cards. Now every card has a star button - click it
  and `pinned: true` is set, and it moves to the top of its column
  (Applied/Interview/Offer/Rejected).

## What this app does

- Board (home page) - each application shown as a card, grouped into
  Applied / Interview / Offer / Rejected. There's a search box to look up by
  company or role, and chips to hide/show entire columns. Every card also has
  a star icon - pin an important company and it moves to the top of its
  column.
- Add page - a form to add a new application. Both company and role are
  required, and there's a check that the job link must start with http:// or
  https://, otherwise it won't save.
- Edit page - you can change any field including status, it shows how many
  days it's been since it was last touched, and if it's been 7+ days on an
  active application it shows an ⏰ warning (7 days is a somewhat arbitrary
  number, it just felt right).
- Stats page - a funnel view (applied -> interview -> offer -> rejected)
  with percentages, and a bar chart for each stage.
- Theme toggle in the navbar, dark/light, which remembers whatever you
  chose.

## Where the class concepts are used

Context API is now only in ThemeContext.jsx (just dark/light mode, with its
own useTheme() hook). The applications data used to be in
context/ApplicationContext.jsx, and has now moved to
store/applicationsSlice.js and store/store.js - the ApplicationContext.jsx
file still exists, but now it's just a small wrapper hook that uses redux
internally (`useSelector`/`useDispatch`), so that the Dashboard/Add/Edit
pages didn't need any changes - they still just call `useApplications()` as
before.

React Router is mostly in App.jsx, with 4 routes total (/, /add, /edit/:id,
/stats), useParams on the edit page and useNavigate to redirect after
saving.

Forms are in AddApplication.jsx and EditApplication.jsx, controlled inputs,
validation runs onBlur, error text under each field.

useState/useEffect are still used for form state and to sync ThemeContext
with localStorage. Syncing applications data to localStorage now happens
through store.subscribe() instead of useEffect (outside the redux store).
useMemo is also used on the board so the whole list doesn't get filtered on
every keystroke, only when the search term or filter actually changes.

## Project structure

```
src/
  store/
    applicationsSlice.js      -> applications state, CRUD, pin/unpin, follow-up logic
    store.js                   -> redux store + the subscribe that saves to localStorage
  context/
    ApplicationContext.jsx    -> small wrapper hook (useApplications), uses redux internally
    ThemeContext.jsx          -> dark/light mode
  components/
    Navbar.jsx                -> nav + theme toggle
    StageRail.jsx              -> the small progress bar on each card
  pages/
    Dashboard.jsx              -> board / home page, pin button is here too
    AddApplication.jsx         -> the add form
    EditApplication.jsx        -> edit + delete form
    Stats.jsx                  -> funnel + bar chart
    NotFound.jsx                -> 404 page
  App.jsx                       -> routes
  main.jsx                      -> entry point (redux Provider is set up here)
  index.css                     -> all the css
```

## How to run

```bash
npm install
npm run dev
```

(After adding Redux, `@reduxjs/toolkit` and `react-redux` are also in
package.json, `npm install` will pick them up too.)

## How it was deployed (on Vercel)

1. pushed to github
2. imported on vercel.com, framework = Vite
3. deployed

I had to add a rewrite rule in vercel.json because without it, refreshing on
a page like /stats would give a 404. It took some time to understand this
was a client-side routing issue, my code wasn't wrong.

## What to add next if there's time

- a real backend so the data isn't stuck in just one browser
- actual notifications, right now it's just a badge inside the app
- csv export - started on it, not sure if it'll be finished by submission or
  not
- a separate filter chip for pinned applications ("Pinned only" or similar)

## Honest limitations

Right now everything is in localStorage. So if I clear the browser data or
open it on my phone, the applications from my laptop won't show up.

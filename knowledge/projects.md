# Projects

The projects Elle Brauchle shows on this site. Six are listed on the Projects
page; five have their own page behind the card, and VisuALL, the newest, is a
card only so far. The site itself is a seventh project.
Last updated 2026-11-11.

## VisuALL: see a renovation or remodel before you commit to it

VisuALL is the newest thing Elle is building. Picturing a space differently
than it looks today is hard. Some people can look at a floor plan and see the
finished room right away; many people cannot, and that makes renovating harder
than it needs to be, because you end up making big decisions about something
you have not been able to visualize yet.

VisuALL does the visualizing for you, so that anyone going into a renovation,
remodel or redesign feels sure about what they are choosing, and has something
they can show a partner or a contractor instead of trying to explain it in
words.

## VisuALL: how it works, scanning a room into a 3D model

You scan your room with your iPhone, or type in the measurements, and it
becomes a 3D model of your own space. From there you try out ideas and see
them right away: take down a wall, add a window, move a doorway, or paint the
walls a color you have been considering. You can save multiple versions of a
room and compare them side by side until one feels right.

## VisuALL: how it is being built

Elle is designing VisuALL in Figma and building it with React and Three.js.
There is no public repo or live link yet, and no detail page for it on this
site: on the Projects page it is a card with a write-up, not a link.

## The Curated Shelf: recommendations from friends in one place

In Elle's words, The Curated Shelf is "a curated digital interface storing all
of my recommendations from friends in one place, a shelf for me to visit later
or share with others". Its cover calls it "Vol. I — Personal Collection" and
"something new to try".

The shelf is divided into bins: books, movies, TV shows, music, restaurants and
recipes. Each bin fills with what is waiting, and a plus button adds something
new. A "New rec" button picks one when she cannot choose.

## The Curated Shelf: who recommended it, and why

Adding something to the shelf asks three things: what it is, who recommended
it, and why they did. A bin opens onto a rotating set of featured picks and
then the full bin with its count, and each card carries the cover art, the
recommender, their note, and Elle's own star rating once she has got to it.

## The Curated Shelf: how it was built

Elle built it with Lovable in a one-hour session, on TanStack Start, React,
TypeScript and Tailwind. The code is public at
github.com/ellebrauchle/The-Curated-Shelf_Loveable_1hr-Session, and its page on
this site is curated-shelf.html, which carries screenshots of the shelf, the
"New rec" form and the Movies bin.

## Hackachusetts 2026: heat island planning tool

At Hackachusetts 2026, a Boston hackathon run by Sundai, Elle and her teammate
Ronaldo Fernandes built a heat island planning tool for city officials. Boston's
hottest afternoons are not evenly hot: the neighborhoods with the least tree
canopy run several degrees warmer than ones that can afford shade.

The tool lets an official track the current state of the heat island effect
across Boston neighborhoods, hear from residents about outdoor comfort, and use
a simulator to see how actions such as planting trees, tree mix, cool roofs and
budget affect those temperatures.

The Projects page links to the event at
sundai.club/events/boston/hackachusetts-with-kiro.

## Petal Ping

Petal Ping is an integration tool that connects to health apps a person already
uses, such as Apple Health, Flo or Natural Cycles, to track menstrual cycles and
symptoms and deliver tailored push notifications. Those are heads-up reminders
for upcoming cycles or symptoms, research-backed health tips, and alerts when a
longer-term trend emerges. A companion app displays the history, with an export
option for medical appointments.

Petal Ping's page on the site is petal-ping.html, and it links to the code at
github.com/ellebrauchle/Cycle-Tracking.

Elle is building it solo, as a free alternative to tools that are either too
limited or too costly. Apple Health offers basic cycle prediction with limited
symptom logging; more capable apps like Flo are typically paid. She chose to
build rather than adopt partly to learn to build software herself.

It starts as a personal tool for Elle, with potential to expand to anyone
managing periods, especially people with irregular or challenging cycles, and
eventually to other health-tracking needs.

## Petal Ping: current scope and status

The current sprint, for the AI Builder Space Proseminar at MIT Sloan, covers the
smallest useful version: pulling real cycle and symptom data from a health app,
sending predictive heads-up notifications, and delivering research-backed tips.
Trend alerts, the medical export and a fully built companion app are out of
scope for now.

Success for the sprint means the integration pulls real data and sends at least
one real predictive notification and one research-backed tip. Predictive
accuracy cannot be fully validated inside the sprint because cycle tracking
works month by month.

Open questions include which app will serve as the data source given Apple
Health integration difficulties, whether data can be pulled automatically or
only by manual export, how notification frequency should be tuned, and how to
fold user feedback into the alerts. The product brief is dated September 30,
2026.

## Task Nest

Task Nest is Elle's collection of productivity tools, ranging from email
condensers to job trackers. It is a set of small tools rather than one product.
It has its own page on the site, task-nest.html, but that page is short: there
is no public repo, live link or write-up for it yet.

## Envelopes: envelope budgeting in a Google Sheet

Envelopes is Elle's personal budgeting tool. It brings the classic envelope
budgeting method into an automated Google Sheet: money is divided between
monthly spending categories, or "envelopes", and the sheet tracks how much is
left in each one.

It securely pulls transactions from credit cards and Venmo through the Plaid
API, and sorts each charge into a category using customizable rules, so the
categorizing is not done by hand.

## Envelopes: how it runs

Envelopes is built with Google Apps Script. It runs on a daily schedule and
sends email alerts when a spending category approaches its limit, which turns
a manual spreadsheet into a hands-off system for staying on budget.

Its page on the site is envelopes.html. There is no public repo for it yet.

## Envelopes: the demo video, walkthrough and screen recording

The Envelopes page, envelopes.html, carries a video: a walkthrough, demo or
screen recording about nine and a half minutes long in which Elle shows the
sheet itself, the rules that categorize each charge, and the email alerts.
It is the only video on the site. Visitors can watch it on the Envelopes
page; it does not play on its own, so press play. There is no YouTube link
for it, and no transcript.

## Project C is the old name for Envelopes

The card now called Envelopes was labelled "Project C" while the project was
unannounced. Project C is not a separate project; anyone asking about Project C
means Envelopes.

## This website

Elle built this site herself. It is a static site with no build step, written in
plain HTML and CSS, laid out from a Claude Design direction, and deployed on
Vercel. The "Curious?" chat in the corner is part of it.

## Case studies and code

Five of the six project cards link to a page of their own: hackachusetts.html,
petal-ping.html, curated-shelf.html, envelopes.html and task-nest.html. VisuALL
is the exception and has no page yet. The Projects page also links to Elle's
GitHub profile at github.com/ellebrauchle; the published code links are Petal
Ping's and The Curated Shelf's.

## What Elle is building at Sloan

Her resume lists her current projects as Petal Ping, this personal website, and
various productivity tools. The AI Builder Proseminar and Product Management Lab
are the courses most directly connected to this work.

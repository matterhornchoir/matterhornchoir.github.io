# Matterhorn Choir website

The website of the Matterhorn Yodel Choir Melbourne, served by GitHub Pages at https://matterhornchoir.org from the `main` branch.

To change the site: commit on a branch, open a pull request and merge it. Pages publishes `main` within a few minutes.

## For volunteers: updating the site in your browser

Everything is done on GitHub's web page. Nothing to install. Changes show on the site a few minutes after they're merged.

Each page is one `.html` file. The header and footer are copied into every page: if you change one, change all six (`index.html`, `about.html`, `events.html`, `photos.html`, `sing-with-us.html`, `contact.html`) in the same go.

Never put a phone number, a home address or a private email in any file. The repo is public and keeps every old version. Use the club email only.

### Add an event

1. Open `events.html` and click the pencil icon (Edit)
2. Follow the "How to edit this page" note at the top of the file: it has a table ready to copy
3. Fill in the date, time, place and event name
4. Click "Commit changes", choose "Create a new branch" and open a pull request
5. After the event, move it to "Past events" as one line

### Add a set of photos

1. Resize each photo to about 1200 pixels wide and save it as `.jpg`
2. Go to the `img` folder, click "Add file", then "Upload files". Type a new folder name first, for example `img/2027-swiss-national-day/`, and name the photos `01.jpg`, `02.jpg` and so on
3. Open `photos.html`, click the pencil icon and copy the ready-made block from the note at the top
4. Paste it above the newest section and change the title, date, caption, file names and photo descriptions
5. Commit on a new branch and open a pull request, as above

Only use photos the club is happy to show in public.

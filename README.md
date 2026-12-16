# Rainwood exercise videos

The videos the Rainwood app plays in Anatomy: each exercise's repetition and the standing figure
turning, for both figures, in dark and light, at 120 and 60 frames a second. The app downloads the
files it needs from this repository's `main` branch (the addresses are in its manifest), checks
each one's size and SHA-256, and keeps them on the phone.

They are made by `scripts/anatomy/video` in the app's repository; see its README. Each file's name
ends with the start of its SHA-256, so a changed video gets a new name and a file's content never
changes. Don't edit, rename or replace files here by hand, and don't delete one while a released
version of the app still lists it.

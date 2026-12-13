# Podcast Sources & References

This repository contains the static GitHub Pages site for the podcast and its
source list. GitHub Pages publishes the repository root from the `main` branch.

The podcast recording is stored in `assets/Podcast.mp4` with Git LFS. The page
references a specific version of that recording through GitHub's raw file URL.
When updating the recording, make sure Git LFS is installed and tracking the
MP4 file, commit the updated LFS object, and update the media URL in `index.html`.

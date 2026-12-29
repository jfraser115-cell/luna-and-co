# LUNA & CO

Interactive dog experience.

## Why the dog isn't showing

The page needs the dachshund image files in `assets/pets/`. Those are binary files and weren't included in the initial push.

## Quick fix

1. Download the working zip from the chat (luna-live.zip)
2. Unzip it
3. On GitHub, go to the repo and click **Add file → Upload files**
4. Drag the entire `assets` folder from the unzipped project into the upload area
5. Commit

Then the page will show the dog and the pose buttons will work.

## Run locally

```bash
python3 -m http.server 8080
```

Open http://localhost:8080
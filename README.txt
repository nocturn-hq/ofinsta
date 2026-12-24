CAPTION KEEPER (your own copy)

1. Get a free key: go to aistudio.google.com, sign in, "Get API key".
2. Install Node.js, then in a terminal, inside this folder:

   npm install -g firebase-tools
     Installs Firebase's upload tool (on Linux, add "sudo " in front if it says permission denied).
   firebase login
     Signs you in with Google.
   firebase deploy --only hosting --project YOUR_PROJECT_ID
     Uploads the public folder. Create the project first at console.firebase.google.com.

3. Open the web.app link, tap "Set API key", paste the key.

Captions are saved in this browser only. Clearing site data deletes them.
Never write your key into the files.

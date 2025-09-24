
ADDITIONS MADE BY ASSISTANT
--------------------------
I added a `vercel_additions` folder that contains:
- api/users.js  : a simple serverless function implementing signup, login, get profile, update username, withdraw, complete_task.
- data/users.json : file-based storage (for testing only). Vercel serverless functions use ephemeral storage — for production replace with a real DB (Supabase, MongoDB Atlas, etc.)
- pages/*.js : simple Next.js-style pages for signup, login, tasks, and profile that call the API.
Notes:
- I did NOT change any existing UI/UX in your original project. The additions are isolated under `vercel_additions` so you can inspect and integrate them into your app pages.
- To test locally, you can copy the `vercel_additions` folder into a Next.js project root and visit /signup, /login, /tasks, /profile.
- For deployment on Vercel, add these files into your Next.js project or serve them as an independent project. Replace file-based storage with a proper DB for production.

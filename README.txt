THE RETURNED FROM HELL — VERCEL STARTER

Files in this folder are a Vercel-ready starter with a Supabase database backend.

Deployment outline:
1. Upload the contents of this folder to a GitHub repository (keep api/ as a folder and index.html at repository root).
2. Import that repository into Vercel.
3. Create a Supabase project and run supabase_schema.sql in Supabase SQL Editor.
4. In Vercel Project Settings > Environment Variables, add:
   SUPABASE_URL = Project URL from Supabase
   SUPABASE_SERVICE_ROLE_KEY = service_role key from Supabase (SECRET; never put in browser code or share it)
5. Redeploy in Vercel.

This starter includes public character registration and status checking. Admin moderation/gallery features are not included in this minimal first deployment. Add them only after the basic portal is online and tested.

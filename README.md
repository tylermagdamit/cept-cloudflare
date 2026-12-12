# CEPT — thesis prototype
Southville-inspired purple, gold and white interface. Not an official school service.

## Deploy the demonstration (no database needed)
1. Extract this ZIP. Create a new GitHub repository named `cept` and upload all extracted files and the public folder at the repository root. Do not upload the ZIP itself.
2. In Cloudflare Workers & Pages, create a Worker by importing the Git repository. Select main; leave build command blank; deploy command `npx wrangler deploy`; root directory `/`. The included wrangler.jsonc publishes only public/. No local installation required.
3. Open your assigned URL. Choose the instructor, student or coordinator demo. Changes persist in this browser only. Reset from sign-in to restore fictional records. No real authentication in demo mode. Never enter real student or patient information.

## Optional shared database (requires setup and testing)
1. Create a free Supabase project. SQL Editor > New query > paste all of setup.sql > Run once in a fresh project.
2. Authentication > Providers/settings: disable public signups. Authentication > Users: manually create three fictional test accounts (coordinator, instructor, student), with confirmed emails and passwords. Copy each user UUID.
3. SQL Editor: replace placeholder UUIDs below with the actual UUIDs, then run:
```sql
insert into public.profiles(id,name,role) values ('COORDINATOR_UUID','Demo Coordinator','coordinator'),('INSTRUCTOR_UUID','Demo Instructor','instructor');
insert into public.profiles(id,name,role,section,instructor_id) values ('STUDENT_UUID','Demo Student','student','BSN 1A','INSTRUCTOR_UUID');
```
4. Project settings/API keys: copy the Project URL and publishable (or legacy anon) key. Edit public/config.js in GitHub, set url and key, then commit. NEVER use service_role, secret key or database password. This public key is intended for browser use; RLS is required.
5. Redeploy automatically. Login using the school-issued accounts. Test instructor grade creation, student isolation, MUD assignment and booking, coordinator completion after shift end. Supabase SQL has not been executed against a live database here. Do not use real records until security and policy review, backup and access-control tests are completed.

## Scope and policy assumptions
- Per-rotation grade: CET 60%, PCCR 20%, NCPs/quizzes/activities 10%, attendance 10%. Eight CET criteria weighted using rating/5. Twelve safety indicators separate; human review of critical breaches. PCCR seven bands and instructor-entered overall mark; no invented criterion weights. No student file submissions or per-term grades.
- 60 penalty entries transcribed in shortened form from source. Three missing-hour entries disabled pending policy. Financial penalties notes only, no payment processing. All shifts eight hours; remaining raw hours floored at zero; displayed shifts rounded up as a provisional policy (confirm treatment of residual four hours). Verified completions count eight hours each. No student self-verification.
- Coordinator manages shifts and MUD reports. School accounts/assignment provisioned by Supabase administrator, not public signup. Grade records append-only, not a complete audit or amendment workflow. In-app activity feed; no email. Instructor verification, schedule editing/reopening, formal overrides, full institutional clearance and student acknowledgment signatures are not implemented. Current instructor assignment is per student, not per rotation. No patient data or actual completed rubric PDFs bundled.
- Free tier subject to provider limits. Demo data is fictional and browser-local; connected mode uses PostgreSQL. No production readiness claim.

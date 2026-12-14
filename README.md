# Carewell Clinic

Vite and React clinic website prototype.

Public pages: Home, Services, Products, Contacts. The map intentionally displays N/A.

Portal roles:
- Admin: dashboard, customers, transactions, services, products, files, staff access information.
- Staff: dashboard, customers, transactions, services, products, files.
- Customer: main profile, transactions, files.

Demo accounts:
- Admin: admin@carewell.demo
- Staff: staff@carewell.demo
- Password: Carewell123!
- Customer accounts are created by clinic staff.

Run locally with npm install and npm run dev.

IMPORTANT: This first build is a browser based UI prototype. Data is stored in localStorage. Customer passwords are not secure, files are links rather than uploads, and this must not be used with real patient information. Before production, connect Supabase Auth, Postgres with Row Level Security, private Storage buckets and short lived signed URLs. Add audit logs, server side validation, backups, privacy notices, and role scoped access. Never store plaintext passwords or publish medical files in public storage.

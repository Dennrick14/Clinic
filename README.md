# Carewell Clinic

Vite and React clinic website prototype.

Public pages: Home, Services, Products, Contacts. The map intentionally displays N/A.

Portal roles:
- Admin: dashboard, customers, transactions, services, products, files, staff access information.
- Staff: dashboard, customers, transactions, services, products, files.
- Customer: main profile, transactions, files.

Demo accounts (all fictional placeholders):
- Admin: admin@carewell.demo / Carewell123!
- Staff: staff@carewell.demo / Carewell123!
- Customer: customer@carewell.demo / Customer123!

The customer login opens a fictional sample profile named Alex Sample. Staff can create additional sample customer profiles from the portal.

Run locally with npm install and npm run dev.

IMPORTANT: This first build is a browser based UI prototype. Data is stored in localStorage. Customer passwords are not secure, files are links rather than uploads, and this must not be used with real patient information. Before production, connect Supabase Auth, Postgres with Row Level Security, private Storage buckets and short lived signed URLs. Add audit logs, server side validation, backups, privacy notices, and role scoped access. Never store plaintext passwords or publish medical files in public storage.

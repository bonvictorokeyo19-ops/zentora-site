ZENTORA V22 – STAFF ACCESS WEBSITE UPDATE

Upload the contents of this ZIP to the existing Netlify site, replacing the previous site files. This package includes the existing public website pages plus accept-invite.html and staff-login.html.

After deployment, confirm Supabase Auth Redirect URLs include https://capable-kelpie-842ce9.netlify.app/accept-invite.html. The invite-zentora-staff Edge Function V22 should also be deployed.

For the existing test staff account: open Staff Sign In, enter the same invited email, tap “Set or reset my password”, then use the newest email link to create a password.

IMPORTANT: staff-login.html currently verifies authentication only. It does not provide operational access to orders, customer information, payments, or staff tasks. Implement and verify backend role-based permissions before exposing those records.

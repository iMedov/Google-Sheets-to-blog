# WordPress Setup (REST API Access)

1) **Enable Application Passwords**
- In WordPress Admin: Users → Profile → *Application Passwords* → Add New
- Name it `make-publisher` and copy the generated password

2) **Permissions**
- Ensure the user has `Author` (create posts) or `Editor` rights
- For custom roles, grant `edit_posts`, `publish_posts`, and `upload_files` if media is used

3) **Authentication**
- In Make.com WordPress module, choose **Basic auth** and use:
  - Username: your WP username
  - Password: the **Application Password** (not your normal password)

4) **Security/CDN**
- If using Cloudflare or security firewall, allowlist Make.com IPs and the `/wp-json/wp/v2/*` path

5) **Post Status**
- For a QA step, configure the module to create posts as **draft**; flip to **publish** when ready

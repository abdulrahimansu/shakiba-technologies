# Shakiba Technologies — pre-launch website

A standalone, responsive static pre-launch prototype using the approved Shakiba Technologies logo. This does not share CrickSha application code, APIs or database.

## Preview locally
From this directory: `python -m http.server 8080`. Open http://localhost:8080.

## Deployment plan
1. Create a **new Vercel project**, named e.g. `shakiba-technologies`. Import a new repository containing this directory, or deploy from this directory using the Vercel CLI. Use framework preset **Other**, no build command, and project root as the output directory.
2. Use Hobby only for personal/non-commercial prototype testing, in accordance with Vercel's terms. The site is explicitly pre-launch and search indexing is disabled. No enquiries, applications, sales, or processing of personal data are enabled. For launch, migrate to a commercial-compatible plan/host.
3. In the new project's Settings > Domains, add `shakiba.cricksha.com`. At the existing domain's DNS provider create only the DNS record Vercel displays for the **shakiba** subdomain (usually a CNAME). Do not change the existing apex domain, www records, nameservers or CrickSha project.
4. Verify the new project and domain in Vercel and check both websites separately. No domain or production deployment has been made by preparing these files.

## Publishing after launch
Confirm legal company name, approved product names and job listings; configure a real secure contact/application process, privacy policy, contact details and applicable hosting plan before removing the preview notice and noindex restrictions.

This task is very similar to one in Section 2 - Task A. The main difference is that let's suppose here we do not know what actually happened, and a boss called us at 2AM in the morning saying the app is down and we need to find out what's going on. Additionally I looked at https://http.cat/ for HTTP Code Errors and used Gemimi to confirm my thought process if its right or wrong and what can be done additionally to prevent the "App is down in production" in the future and what to look for.

1. My Initial Approach & Identification

When an application goes down, my first step is to look at the system as a whole rather than diving into random code changes. In this simulation, I followed a logical check of the components:

Manual Verification: I first confirm the outage by trying to access the service myself to rule out local client-side issues.
Architecture Review: I compare configuration of all components (Proxy,App,Database). Just like in Section 2 - Task A, I look for mismatches in ports or env. variables that could cause a "502 Bad Gateway" error.

2. Step-by-Step Investigation Process

If the cause isn't immediately obvious, I will follow these technical steps:

Check Infrastructure Health: Monitor CPU and RAM usage.

Analyze Logs: Use docker logs or centralized logging tools to find specific error traces (e.g., "Out of memory", "Database connection timeout", or syntax errors after a new push).

Check Deployment History: I check if a new version was deployed recently. If the downtime correlates with a new release, the fastest fix is an immediate rollback to the last stable version of an app.

3. How to Prevent This in Production

To avoid these incidents in a live environment, we should not rely on manual checks alone. Instead we should do:

Environment Variables: Use a single source (like a .env file) for ports and API keys so that the Proxy and the App are always synchronized. (Mentioned in README.md of Section 2 - Task A)

Automated Health Checks: If the app stops responding, the system should automatically try to restart the container.

CI/CD Integration Testing: Implement automated tests in the pipeline. If a code change causes a 502 error during the staging phase, the pipeline should block the deployment before it ever reaches real users. (Continuous Integration/Continuous Delivery/Deployment loop)

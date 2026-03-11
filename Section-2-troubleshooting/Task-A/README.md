1. Identify the root cause of the 502 error

To understand the problem,I first looked at the code as a whole in one file and I noticed a logical mismatch in the ports. In "docker-compose.yml", app expects and listens on port 3000 and "server.js" confirms it through "const PORT = 3000;".
However in the "nginx.conf" the proxy_pass was trying to send traffic to "http://web:8080;". Since there is nothing running on that port the Nginx throws a 502 Bad Gateway error.

2. Apply a fix

I updated in the nginx.conf the proxy_pass web port from 8080 to 3000 so that it routes correctly.

3. Explain how to prevent this in production

Relying just on "paying attention" is not enough in a live production environment. To prevent port mismatches, we can do:

Using Environment Variables: Instead of hardcoding port numbers across multiple files, we can use a ".env file" (e.g., APP_PORT=3000). Both the application and Nginx config can dynamically load this single variable, ensuring they are always perfectly synchronized.

Automated CI/CD Testing: Implement an automated test before deployment. The pipeline should spin up the containers and send a simple HTTP GET request. If the server returns a "502 error" instead of a "200 OK", the deployment to the live production server is automatically blocked.

# chromeproxy
Installation steps
1. Replace your local project
- Back up your existing project.
- Extract the ZIP into C:\xampp\htdocs\.
- Rename the extracted chromeproxy_work folder to chromeproxy.
2. Install the browser service

Open Command Prompt and run:
cd C:\xampp\htdocs\chromeproxy\remote-browser


Copy .env.example to .env, then run:
npm install
npx playwright install chromium
npm start


Keep this Command Prompt window open.

3. Start ChromeProxy

Start Apache and MySQL in XAMPP.

Open:
- Public page: http://localhost/chromeproxy/
- Admin page: http://localhost/chromeproxy/admin/

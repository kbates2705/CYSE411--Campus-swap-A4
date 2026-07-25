# Assignment 4 Write-up — <Sophia Bates>

## V1 — SQL Injection
- Exploit (login bypass): <payload> — I used quartermaster -- as the username and entered any password. This worked because the singe quote ended teh username value and '--' commented out the password check. 
- Exploit (UNION exfil): <payload> — I used a 'UNION SELECT' payload in the search box to pull information from the users table. I recovered usernames, passwords, and credit balances, including the quartermaster account. 
- Fix: <what you changed in /login and /search> I changed the /login and /searxg database queries to use '?' placeholders and passed the user input seperately. This prevent the input from being treated as part of the SQL command. 

## V2 — Stored XSS
- Exploit: <payload> — I posted <script>alert(document.cookie)</script> as a comment. The comment was stored in the database and executed when another user opeed the item pagee, which allowed the script to read the session cookie. 
- Fix: <encoding change> + <the CSP header you added> + <HttpOnly>. _ changed the comment output from ${c.body} to ${esc(c.body)} so HTML is displayed as plain text. I also added a Content-Security_policy header and added the HttpOnly option to the session cookie
- One sentence: CSP helps beacuse it blocks unauthorized scripts from executing even if an output-escaping mistake is missed somewhere else in the application. 
## V3 — CSRF
- Exploit: <how csrf-poc.html works> — The csrf-poc.html page contained a hidden form that automaically submitted a transfer request to /wallet/transfer. The attack worked because the browser automatically included the loggin-in user's session cookie with the forged request. 
- Fix: <the token mechanism> + <SameSite change>. I generated a random CSRF token for each session, added it as a hidden field in the wallet form, and checked it before completing a transfer. I also changed the session cookie to use SameSite: strict. 
- One sentence: The attacker cannot forge a vlaid token becuase it is randomly generated, stored in teh victim's session, and it is not available to the attacker's website. 

## Time spent
<hours> — n/a
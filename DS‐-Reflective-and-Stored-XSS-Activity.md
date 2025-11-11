<script>alert(1)</script>
1. Screenshots of successful completion of Levels 1

Before:
<img width="1416" height="1582" alt="image" src="https://github.com/user-attachments/assets/6658bdba-8b47-4828-b801-8db5fe88a257" />


Expected:
<img width="1418" height="1594" alt="image" src="https://github.com/user-attachments/assets/51bc32f8-ce17-4dd3-95b0-0cb694fb0fb7" />

Reflection XSS Description: 

Reflective XSS is a one-shot attack where the malicious code rides along with a request and bounces straight back in the response, running in the victim’s browser only if they load a booby-trapped link or submit attacker-controlled input that the site echoes without safe encoding. Think of a search page that prints your query; if it prints raw HTML/JS from the URL, an attacker can send a link that makes the page include and execute that script in the site’s context when the target clicks it, enabling things like cookie theft or actions as the user


2. Screenshots of successful completion of Levels 2

Before:
<img width="1418" height="1594" alt="image" src="https://github.com/user-attachments/assets/eb4be533-8dfb-40b8-ba12-b82ea7693ae4" />


Expected:
<img width="1418" height="1594" alt="image" src="https://github.com/user-attachments/assets/3399f769-3f26-4d16-937d-2d9f693afc54" />

Stored XSS Description:

Stored XSS is a “plant it once, trigger many times” attack where the payload gets saved by the application—like in a comment, profile, or message—and is served to every viewer later, executing in their browsers whenever they load the affected page. Because the code persists on the server or data store, the attacker doesn’t need to keep sending links; any user who views that content runs the script, which can lead to widespread session hijacking, account takeover, or data exfiltration across many users
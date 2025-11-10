<script>alert(1)</script>
1. Screenshots of successful completion of Levels 1

Before:
<img width="1416" height="1582" alt="image" src="https://github.com/user-attachments/assets/6658bdba-8b47-4828-b801-8db5fe88a257" />


Expected:
<img width="1418" height="1594" alt="image" src="https://github.com/user-attachments/assets/51bc32f8-ce17-4dd3-95b0-0cb694fb0fb7" />

Reflection XSS Description: 

Reflective XSS is a one-shot attack where the malicious code rides along with a request and bounces straight back in the response, running in the victim’s browser only if they load a booby-trapped link or submit attacker-controlled input that the site echoes without safe encoding. Think of a search page that prints your query; if it prints raw HTML/JS from the URL, an attacker can send a link that makes the page include and execute that script in the site’s context when the target clicks it, enabling things like cookie theft or actions as the user


2. Screenshots of successful completion of Levels 2

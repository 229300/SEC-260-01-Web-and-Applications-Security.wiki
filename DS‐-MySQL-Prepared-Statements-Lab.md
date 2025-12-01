1. Using the birthday.html I will create a version using prepared statements
2. Copy birthday.html to birthday-sec.html. 
* sudo cp birthday.html birthday-sec.html
* ls (if in /var/www/html) to check successful copy)
* nano birthday-sec.html
3. Update the new birthday-sec.html file to point to birthday-sec.php (it currently points to "birthday.php"
* Edit the file
* Control s
* Control x
* Looks like:
<img width="829" height="275" alt="image" src="https://github.com/user-attachments/assets/6d8e8314-6af1-446a-8527-0ca7e82589df" />

4. Create birthday-sec.php using prepared statements
* nano birthday-sec.php (to create)

5. Teacher instructions:
* <img width="1371" height="1199" alt="image" src="https://github.com/user-attachments/assets/f0e134b3-6bb7-4aa7-9efd-2fe1d4b02494" />

6. Research mainly adds:
* $stmt->close();
* $mysqli->close();
* Additions: <img width="1276" height="1080" alt="image" src="https://github.com/user-attachments/assets/dc93a1f4-0230-463e-b220-fa9886a08490" />

7. Save the script:
* control s
* control x

8. My complete birthday-sec.php script:
* Mine looks like: <img width="1559" height="1142" alt="image" src="https://github.com/user-attachments/assets/ed9db8d0-90e1-45b0-b34d-e7bb19a477bd" />


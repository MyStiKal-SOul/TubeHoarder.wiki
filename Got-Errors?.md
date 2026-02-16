## **[Errno 2] No such file or directory:**

Example URL entry 
https://www.youtube.com/watch?v=YeCn3or0XWs&list=PLbpi6ZahtOH7MBdd2q811v_7Tu31vnsyq&index=1

Solution: 
The example URL points to a playlist, and the application isn’t designed to process playlist links. Using it will cause errors and missing data in the report. To fix this, remove the playlist portion of the URL — everything starting with "&list". Once that section is deleted, the URL will work correctly.

Incorrect URL
https://www.youtube.com/watch?v=YeCn3or0XWs&list=PLbpi6ZahtOH7MBdd2q811v_7Tu31vnsyq&index=1

Correct URL
https://www.youtube.com/watch?v=YeCn3or0XWs

## **Issue: Video codec not supported**
Solution:
Download VLC Player from https://www.videolan.org/vlc/ and use VLC to play the downloaded videos. 

## **Issue: The Acquisition Queue is stuck! **

Check for a duplicated URL provided in the URL section. Please double-check the URLs, and if the error persist please submit a issue ticket on my GitHub. 
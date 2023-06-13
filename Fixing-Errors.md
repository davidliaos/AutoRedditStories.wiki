This project has multiple failsafes to stop errors but some may still pop up. There is proper error handling and this page will be updated with more information soon. 
#Examples
```
Error 500 occurred for input chunk: Then read the comments. Then just leave me alone. Thank you all for your comments. I'm going to show my therapist the post when I see her and talk it through, but honestly it has helped alot. Even if I did cry quite a bit. I'm going to sleep now and won't be back on this post. But thank you all ♥️
Unicode (9829), ♥, shown (1) times
Unicode (65039), ️, shown (1) times
```
If you see Error 500, this is an issue with the API endpoint that handles the TTS creation. The API endpoint does not have any pre processing, therefore my project needs to handle it on its own. If the error is shown then a Unicode function will be called to try and identify the issue. 
Please note that I have not accounted for all the Unicode characters in existance, therefore some may slip through the cracks. Please submit a PR if you run into any missing preprocessing.
# Instagram
Repo for storing scripts for Instagram

## CancelPendingFollowRequests
Script for cancelling pending follow requests of an instagram id

Steps to follow -

1. Open a tab in browser.
2. Open instagram and login to your profile.
3. After logging in, make sure the url is just "instagram.com"
4. In the script, replace the userNames with your actual pending follow requests usernames. You can get those by following these steps - https://www.wikihow.com/View-the-List-of-People-You-Have-Requested-to-Follow-on-Instagram. Use any python script or AI tools to extract usernames with double quotes and comma separated.
5. Now in the instagram tab, open console and paste the updated script.
6. See the magic unfold. The script has adequate timeouts added to avoid instagram rate-limiting or blocking account. Tried with 600+ usernames in a single go.


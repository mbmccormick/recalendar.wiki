1. Fork klimeryk/recalendar on GitHub.
2. Create a free account on Heroku, if you don't have one already.
3. Create a new app on Heroku for recalendar.
4. In your newly created app on Heroku, click the Deploy menu, then click Connect to GitHub, and then complete the authorization flow.
5. In the new Connect to GitHub section on Heroku, search for your forked recalendar repo and click Connect.
6. In the new Automatic Deploys section on Heroku, click the Enable Automatic Deploys button.
7. Finally, in the Manual Deploy section on Heroku, click the Deploy Branch button to trigger the first deployment.
8. After some time, the build will complete and the app will deployed on Heroku.
9. You can now make edits to your recalendar `config.php` on GitHub and changes will automatically be deployed to Heroku where you can generate your calendar PDF by visiting `https://<your app name>.herokuapp.com/generate.php`.
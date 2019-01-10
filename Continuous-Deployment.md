This consists in the process of automating the deployment of applications once a triggered build from a continuous integration platform has been successful.

Actually the process is really simple and opens the possibility of adding independent applications for each branch.

### Steps:

1. Followed the tutorial on [EGC-wiki](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_(Heroku)) and created a Heroku Procfile along with the new app.

2. Adding needed information in _.travis.xml_, this information is related to the creation of a new job, this new job will be triggered once the tests of python's version 3.5 and 3.6 has passed. This job has the duty of identifying which is the platform to deploy, the app name and api key (along with some other minor information such as skip the tests since they have to be successful in order to launch the job and it was just tested making the process repetitive, unnecessary and slower).

    2.1. To generate the api key I normally use the command provided by travis cli, which obtains the heroku API key and adds it to the _.travis.xml_ file (Be careful since you need to modify _.travis.xml_ after you used the command, the api key will be available inside)

    ```
    travis encrypt $(heroku auth:token) --add deploy.api_key
    ```

3. Next, we add the changes needed to _decide/decide/settings.py_ which are described in the [EGC-wiki](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_(Heroku))

4. Finally, we can do a change and commit/push the changes to the master branch so you can check that your changes are actually deployed after a successful build.

5. If you need to create a super-user (admin), you can use the following command in your terminal (logged with locaste's account)

```
heroku run  -a locaste-decide "sh -c 'cd decide && python manage.py createsuperuser'"
```

6. In case that you have any trouble you can always go to [locaste-decide deploy](https://dashboard.heroku.com/apps/locaste-decide/deploy/github) and **force a manual deploy of the branch you want, this enables an easy proccess for creating new apps with the different branches in the blink of an eye**.
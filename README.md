# job-tracker-gmail-setup

Setup guide for the <a href="https://github.com/Haolinc/job-tracker">Job Tracker application</a> on how to create a Google Cloud project, enable the Gmail API, and generate the OAuth credentials the app needs.

## Gmail API setup

1. Go to [console.cloud.google.com](https://console.cloud.google.com) and sign in with the email account you want the Job Tracker to manage.

2. Click **Select a project** as shown in the image.

   ![Select a project](docs/images/step-01.png)

3. Click **New project**.

   ![New project](docs/images/step-02.png)

4. Click **Create**.

   ![Create project](docs/images/step-03.png)

5. After the Google Cloud project has been created, click **Select Project**.

   ![Select project notification](docs/images/step-04.png)

6. After the page loads, click **Enabled APIs & services**.

   ![Enabled APIs & services](docs/images/step-05.png)

7. Click **Enable APIs and services**.

   ![Enable APIs and services](docs/images/step-06.png)

8. Search for "gmail" in the search bar and click **Gmail API**.

   ![Search for Gmail API](docs/images/step-07.png)

9. Click **Enable**.

   ![Enable Gmail API](docs/images/step-08.png)

10. Click **Credentials**.

    ![Credentials](docs/images/step-09.png)

11. After the page is loaded, hover over and click **Create credentials**, then click **OAuth client ID**.

    ![Create credentials — OAuth client ID](docs/images/step-10.png)

12. Click **Configure consent screen**.

    ![Configure consent screen](docs/images/step-11.png)

13. Click **Get started**.

    ![Get started](docs/images/step-12.png)

14. Enter your desired app name (or simply "Job Tracker") and select your own email in the **User support email** section.

    ![App name and support email](docs/images/step-13.png)

15. Select **External** in **Audience** section, as shown in the image.

    ![Audience — External](docs/images/step-14.png)

16. Enter your own email address for **Contact Information**.

    ![Contact information](docs/images/step-15.png)

17. Then select **Finish**.

    ![Finish](docs/images/step-16.png)

18. Once that's done, click **Create OAuth client**.

    ![Create OAuth client](docs/images/step-17.png)

19. Make sure to select **Web application** for **Application type**, set **Authorized JavaScript origins** to `http://localhost:5173`, and set **Authorized redirect URIs** to `http://localhost:3001/api/auth/google/callback`.

    ![OAuth client configuration](docs/images/step-18.png)

20. Finally, copy the **Client ID** and **Client Secret** into the Job Tracker application launcher config.

    ![Client ID and Client Secret](docs/images/step-19.png)

21. Then click **Audience** in the sidebar.

    ![Audience in the sidebar](docs/images/step-20.png)

22. Scroll all the way down and click **Add users** under **Test users**.

    ![Add users](docs/images/step-21.png)

23. Add the email address(es) you want the Job Tracker application to read.

    ![Add users dialog](docs/images/step-22.png)

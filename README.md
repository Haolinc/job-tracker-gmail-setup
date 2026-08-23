# job-tracker-gmail-setup

Setup guide for the <a href="https://github.com/Haolinc/job-tracker">Job Tracker application</a> on how to create a Google Cloud project, enable the Gmail API, and generate the OAuth credentials the app needs.

Google has no API that creates an OAuth client for you, so the four sections below are the shortest path that exists.

**Each section gives you two routes to the same place.** A **shortcut** link that opens the exact console page you need, and a collapsible **click through the console yourself** walkthrough with a screenshot for every step. The shortcut is faster; the walkthrough shows you where things actually live, which helps if Google has moved a page or you would simply rather see it. Take whichever you prefer, and feel free to mix them section by section.

**Before you start:** section 3 asks for an **Authorized redirect URI**. The Job Tracker launcher shows the exact value under **Config -> Google Cloud setup**, already matching the port it is configured to use. Copy it from there rather than typing it out.

**Contents**

1. [Create a project and turn on the Gmail API](#1-create-a-project-and-turn-on-the-gmail-api)
2. [Fill in the consent screen](#2-fill-in-the-consent-screen)
3. [Create the OAuth client](#3-create-the-oauth-client)
4. [Add yourself as a test user](#4-add-yourself-as-a-test-user)
5. [Checking it worked](#checking-it-worked)

## 1. Create a project and turn on the Gmail API

Creates the Google Cloud project that will hold your credentials, and switches on the Gmail API inside it.

> **Shortcut:** [open the project picker with the Gmail API ready to enable](https://console.cloud.google.com/flows/enableapi?apiid=gmail.googleapis.com). Pick a project or create one, then click **Enable**. That single page covers this whole section.

<details>
<summary><b>Or click through the console yourself</b></summary>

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

</details>

## 2. Fill in the consent screen

This is the screen Google shows when the app asks for access to your Gmail.

> **Shortcut:** [open the Google Auth Platform overview](https://console.cloud.google.com/auth/overview) and click **Get started**.

Whichever route you take, the form asks for:

- **App name**: anything you like, "Job Tracker" is fine
- **User support email** and **Contact Information**: your own address
- **Audience**: **External**. **Internal** only exists for Google Workspace organizations, so a personal Gmail account will not offer it

<details>
<summary><b>Or click through the console yourself</b></summary>

1. Click **Credentials**.

   ![Credentials](docs/images/step-09.png)

2. After the page is loaded, hover over and click **Create credentials**, then click **OAuth client ID**.

   ![Create credentials, OAuth client ID](docs/images/step-10.png)

3. Click **Configure consent screen**.

   ![Configure consent screen](docs/images/step-11.png)

4. Click **Get started**.

   ![Get started](docs/images/step-12.png)

5. Enter your desired app name (or simply "Job Tracker") and select your own email in the **User support email** section.

   ![App name and support email](docs/images/step-13.png)

6. Select **External** in the **Audience** section, as shown in the image.

   ![Audience, External](docs/images/step-14.png)

7. Enter your own email address for **Contact Information**.

   ![Contact information](docs/images/step-15.png)

8. Then select **Finish**.

   ![Finish](docs/images/step-16.png)

</details>

## 3. Create the OAuth client

Produces the **Client ID** and **Client Secret** that the launcher needs.

> **Shortcut:** [go straight to Create OAuth client](https://console.cloud.google.com/auth/clients/create).

Whichever route you take, the form needs exactly two things:

- **Application type**: **Web application**
- **Authorized redirect URIs**: one entry, the value the launcher shows under **Config -> Google Cloud setup**. It looks like this, and the port has to match the one the launcher is running on:

  ```
  http://localhost:3001/api/auth/google/callback
  ```

  Google matches that string exactly, so copy it rather than typing it. If you later change the launcher's port, change it here too, or sign-in fails with `redirect_uri_mismatch`.

Copy the **Client ID** and **Client Secret** into the launcher before you close the page. Google shows the secret in full only once, at creation.

<details>
<summary><b>Or click through the console yourself</b></summary>

1. Click **Create OAuth client**.

   ![Create OAuth client](docs/images/step-17.png)

2. Select **Web application** for **Application type**, then add the redirect URI from above under **Authorized redirect URIs**.

   ![OAuth client configuration](docs/images/step-18.png)

3. Copy the **Client ID** and **Client Secret** into the Job Tracker launcher's **Config** panel, then press **Save**.

   ![Client ID and Client Secret](docs/images/step-19.png)

</details>

## 4. Add yourself as a test user

Your project stays in **Testing**, which means only the addresses listed here can authorize it. Add the account whose Gmail you want the Job Tracker to read.

> **Shortcut:** [open Audience](https://console.cloud.google.com/auth/audience), scroll to **Test users**, and click **Add users**.

<details>
<summary><b>Or click through the console yourself</b></summary>

1. Click **Audience** in the sidebar.

   ![Audience in the sidebar](docs/images/step-20.png)

2. Scroll all the way down and click **Add users** under **Test users**.

   ![Add users](docs/images/step-21.png)

3. Add the email address(es) you want the Job Tracker application to read.

   ![Add users dialog](docs/images/step-22.png)

</details>

### Two things to expect

**"Google hasn't verified this app"** appears when you connect Gmail. That is normal: the OAuth client is one you created for yourself, and verification is something apps go through before being released to the public. Choose **Advanced**, then **Go to Job Tracker (unsafe)**. Nobody else's app is involved.

**You will need to reconnect Gmail every 7 days.** Google expires the sign-in on projects that are in **Testing**. Just click **Connect Gmail** again; nothing is lost, and already-synced applications stay on the board. (Publishing the app removes that expiry, but Google will not let you publish until the **Branding** page is fully filled in, so it is rarely worth the detour for a personal setup.)

## Checking it worked

Back in the Job Tracker launcher, with the **Client ID** and **Client Secret** pasted into **Config**, press **Save**. The launcher checks the pair against Google straight away and names the section to revisit if it is rejected, so a mistyped secret shows up here instead of later at **Connect Gmail**.
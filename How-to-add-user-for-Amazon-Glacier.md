Go to [AWS console](https://console.aws.amazon.com) and create new user or use amazon email/password to login.


Then go to [Security Credentials](https://console.aws.amazon.com/iam/home?#security_credential) page and click button **Get Started with IAM Users**.

![sec_cred](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/sec_cred.png)


Then you get to **Your Security Credentials** panel. Click **Users** in right bar.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/sec_cred_panel.png)


Ok, now you can see list of your users. Click button **Create New User**.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/users.png)


Now you on page for creating some new users. Enter name your Glacier user and click **Create** button.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/new_user.png)


Your user created. Click **Download Credentials** button to save access data for your new user then **Close**.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/new_user_download_cred.png)


Now you have user. Click on the row of him to view details.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/glacieruser.png)


As you can see your user has no any permissions. Fix it, click **Attach Policy** button.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/glacieruser_panel.png)


On this page you can add any policies for your user. Enter **glacier** to search box to find Glacier policies. Check **AmazonGlacierFullAccess** then click **Attach Policy** button.

![sec_cred_panel](https://raw.githubusercontent.com/fiftin/how-to-add-user-for-amazon-glacier/master/glacieruser_add_policy.png)


Great! Now you left to [set up the connection](https://github.com/fiftin/oblqo/wiki/How-configure-connection-with-using-Credentials-file) in **Oblqo**.


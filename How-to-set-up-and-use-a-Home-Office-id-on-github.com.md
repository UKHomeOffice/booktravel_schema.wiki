If you already have a personal and/or other github account, you will need to use a different Home Office account for working on this project. You will need to clone the project using your Home Office account if you want to push changes later, and you will need to change your local project git config to specify your Home Office id.

If you look at the clone link (and you need to ensure that you select ssh), you will see that github.com is followed by a colon and "UKHomeOffice". The ssh clone command can use this identifier to select the github account that you want to associate with this host. The steps you need to perform are:

* In your .ssh directory, create a file called "config" (or add to it if you already have one). Add a section like this:
<code><pre> 
Host github.com-UKHomeOffice
    HostName github.com
    User git
    IdentityFile ~/.ssh/the-key-you-use-for-your-homeoffice-account
</pre></code> 
Note that here you must separate the "github.com" and the "UKHomeOffice" identifier WITH A DASH rather than a colon.

* Check that the above works by testing it as follows:
<code><pre>
ssh -T github.com-UKHomeOffice
</pre></code> 
You should get a "Hi {yourusername}..." response telling you that you've successfully authenticated but GitHub doesn't provide shell access. If you don't see this then there's a problem for you to fix before you can continue!

* Now you can git clone the repository, and your Home Office key will be used by ssh by matching the hostname with the section you have just added to the .ssh/config file.

* After you have cloned the repository, you need to amend the config of this repository with the following commands. Make sure you are in the repository and then:
<code><pre>
git config user.name {yourusername}
git config user.name {youremail}@digital.homeoffice.gov.uk
</pre></code> 

* You can test that all is working by simply running git push before having made any changes.
That config will be remembered whenever you are working on this repository.

# Pre-requisites
To start with PnP PowerShell, you need to download and install Windows Management Framework 5.1 from https://www.microsoft.com/en-us/download/details.aspx?id=54616 (Select the appropriate download as per your operating system)
Open SharePoint Online Management Shell or Windows PowerShell as Administrator and Run:
Install-Module SharePointPnPPowerShellOnline

# Create SharePoint Site for Ramadan App
Use the following script to create SharePoint Online Site.
* Edit script file “1.CreateSite.ps1”.
* Replace <<tenant>> with the customer tenant.
* Run script file “1.CreateSite.ps1 script” in windows PowerShell.
* When prompt to login, use SharePoint Admin credentials.

# Restore SharePoint Site Content
Use the following script to import the Ramadan App SharePoint Site . 
* Edit script file “2.ApplyTemplate.ps1”.
* Replace <<tenant>> with customer tenant.
* Make sure that the path of “listemp_v16.xml” is correct.
* Unzip SiteAssets Folder and place it in the same directory of listemp_v16.xml.
* Run the script in Windows PowerShell.

# Import the Riddle app
Steps to import the riddle power app and two power flow. The first flow will be used to check if the user already tried to answer the riddle, while the second flow is used to submit the user answer.
* Sign in to Business Apps | Microsoft Power Apps
* From left menu go to “Apps”
* From upper menu go to “Import Canvas App”.
* Click on Upload and browse to the location of “RamadanRiddleApp.zip”.
* Click on the SharePoint connection.
* Click on “+ Create New”.
* From upper ribbon click on “+ New Connection”.
* Choose “SharePoint”.
* Choose “Connect directly (cloud-services)”.
* This will open pop up – sign in in that pop up.
* Go back to the previous screen and choose the connection and click on “Save”.
* Click on “Import”.
* You should receive the following message.
* Browse to Power Automate | Microsoft Power Platform
* Make sure that the following two flows have been created.
* Edit “RamadanCheckUserAnswer “Flow.
* In the “initialize SharePoint URL” activity change the value with the SharePoint URL that was created by the script.
* Click “Save”.
* Go back to My Flow screen. On the context menu click on “Turn on”.
* Next Edit the flow “RamadanPowerApps Flow”
* In the “initialize Variable” Activity – Change the value to the SharePoint site URL.
* Save the flow.
* Click on the context menu of “RamadanPowerApps Flow” and click on “Turn on”.
* Go back to “my flows” page.
* Go to PowerApps studio.
* Click on the context menu of “RamadanRiddlePowerApps” “…”  and from the upper Menu click on “Share”.
* Type “Everyone” to grant everyone access on the app and click on “Share”.
* Click on the context menu of “RamadanRiddlePowerApps “…” and from the upper menu.
* Click on “Details”.
* Copy the web link.
* Open the following link https://<<tenant>>.sharepoint.com/sites/RamadanApp/sitePages/Fazoora.aspx
* Edit the page.
* Edit the PowerApps webpart at the bottom of the page.
* Paste the web link of the power app.
* Click on “Allow” inside the PowerApps.
* Republish the SharePoint Page.

# Create Yammer community
Yammer group will be created and it will be displayed on SharePoint page . The yammer feed will be used as a social feed for the users.
* Go to www.yammer.com
* Create a new public community.
* Edit Page https://<<tenant>>.sharepoint.com /sites/RamadanApp/SitePages/Share-your-dish.aspx
* Edit the conversation webpart (Yammer) and select the new community that you created in Yammer.

# Import Ramadan Teams App
The app is consisted of SharePoint tabs. Follow these steps to modify the manifest and upload the team app.
* Unzip Ramadan App.
* Edit the manifest file.
* replace <<tenant>> with the customer tenant.
* Zip the manifest file with the other two files.
* Upload solution to teams.
 
# Configure SharePoint Site
* Go to Sharepoint site https://<<tenant>>.sharepoint.com /sites/RamadanApp .
* Click on “Site Settings”.
* Click on “Change the look”.
* Select “Theme”.
* Select “Dark yellow” and click “Save”.
* Grant the users read permissions on SharePoint portal.
* Go to SharePoint Site.
* Go to Site Contents.
* Click on SharePoint list “userPointslist” .
* From site settings go to “list Settings”.
* Click on “Permissions for this list”.
* From upper ribbon click on “Break inheritance”.
* Grant the users contribute permissions on this list.
* Edit “3.HideLists.ps1” script.
* Replace <<tenant>> with customer tenant.
* Run “3.HideLists.ps1” script.

# Configure Iftar Counter Site
Everyday Site admin has to a new set Iftar Time .
* Go to Iftar page, the default one is https://<<tenant>>.sharepoint.com/sites/RamadanApp.
* Click on “Edit” to edit the page.
* Edit “Countdown to Iftar”.
* Set Date and Time reflect the date and time for Iftar of that day.
* Click “Republish”.

# Configure Riddle Questions
The riddle app is developed to display one question for every day. 20 questions for the working days of Ramadan month. The questions are about how to use teams. 
Every user has only one chance to answer the riddle of the day and he gets 30 seconds to submit his answer.
If you want to display one question for testing purpose.
* Go to the following URL https://<<tenant>>.sharepoint.com/sites/RamadanApp/Lists/QnA/AllItems.aspx
* Change the “QuestionDate” field for one of the question to be today’s date.

# Deploy Ramadan Communicator
Please follow the steps on GitHub to deploy the Ramadan communicator.
[https://github.com/OfficeDev/microsoft-teams-apps-company-communicator](https://github.com/OfficeDev/microsoft-teams-apps-company-communicator)


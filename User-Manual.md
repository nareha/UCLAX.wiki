# Installation
* To install our application, first clone the directory: `git clone https://github.com/nareha/UCLAX`. Then complete the Amazon SES Setup section and React Oauth 2 Setup section to modify the project code, before completing the remaining steps below.
To deploy this application, you can do so locally by:
1. Cloning the repository
2. Entering the /frontend directory
3. Running `npm install` to install the necessary dependencies
4. Running `npm start` to start the frontend React application
5. Entering the /backend directory in a new terminal
6. Running `npm install` to install the necessary dependencies
7. Compiling the TypeScript code by running `tsc` or `tsc -w` to watch for changes
8. Running `npm start` to start the backend Node.js server

# Amazon SES Setup
Login or create an AWS Root User [here](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fportal.aws.amazon.com%2Fbilling%2Fsignup%2Fresume&client_id=signup&code_challenge_method=SHA-256&code_challenge=jLGTZqeXCCMvg7WhOhNME19O-DrKK7hIZOxNL7vPtqM). Then create an AWS SES Project [here](https://aws.amazon.com/ses/). Then visit the [Identities Page](https://us-east-2.console.aws.amazon.com/ses/home?region=us-east-2#/identities), and verify all user emails for users you would like to be able to use the UC LAX app. Next, in order to get credentials for your AWS SDK, folllow this [tutorial](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/loading-node-credentials-shared.html). Visit the IAM Identity Center in AWS, and on the right side, in the Settings Summary Tab, visit the AWS access portal URL. At this URL, login with your IAM user credentials. Once logged in, click the dropdown on the account, and then visit the Access keys link. Here, you will get the values of AWS access key ID, AWS secret access key, and AWS Session Token. You can paste these values into line 34-36 of [SubmissionPage.tsx](https://github.com/nareha/UCLAX/blob/main/frontend/src/components/SubmissionPage/SubmissionPage.tsx). These credentials expire every few hours based on your AWS IAM credential settings, so you will need to re-retrieve new credentials each time after they expire.

# React Oauth 2 Setup
Create a Google Cloud Project [here](https://developers.google.com/workspace/guides/create-project). Then visit this [dashboard](https://console.cloud.google.com/apis/dashboard). On the left side, click on the OAuth consent screen tab and follow the instructions to create and register an OAuth consent screen. Now, switch to the Credentials tab displayed on the left side, and you will have a client ID under OAuth 2.0 Client IDs. Copy this value, and paste it into line 24 of [App.tsx](https://github.com/nareha/UCLAX/blob/main/frontend/src/App.tsx).
# Use Instructions

## 1. Login 
* To start, click the "Login with UCLA Gmail" on the bottom center of the home page.
![unverified home page](https://i.imgur.com/YNRmyAw.png) 
* You will be prompted to sign up with Google; you must use a UCLA Gmail or you will receive a login error.
![google login page](https://i.imgur.com/On4X4hS.png)
![login error](https://i.imgur.com/d5zdmoL.png)
* Upon successful login, you will be redirected to the home page which will display "Verified! Start moving by navigating to the other pages." and show the other pages in the navbar. 
![verified home page](https://i.imgur.com/6C7dS29.png) 

## 2. Submit Rideshare Entry
* Navigate to the "Submit Ride" page via the navbar to submit a rideshare entry. This is required if you wish to receive matches by email, but optional if you wish to search for matches manually. 
* Fill out the form with your earliest and latest acceptable departure times, your desired start location and destination, contact info, and optionally the max number of people you're willing to rideshare with. 
* When you are finished filling out the form, use the "Submit" button to submit the form. 
* Please note that each user is only allowed one active submission. New submissions will overwrite old submissions. 
![rideshare submit page](https://i.imgur.com/C7r04Dy.png)

## 3. Receive Matched Email
If you submitted a rideshare form, the matching algorithm will match you with users who are traveling from the same location to the same destination within your acceptable departure timeframe. You will receive emails with each match found so you can reach out to coordinate ride sharing!
![match email 1](https://cdn.discordapp.com/attachments/1204958185245515806/1217933337369382983/image.png?ex=6605d3cf&is=65f35ecf&hm=952ba7b9ca7b5bec646e6f5864084c7474cbba4b2328a843bef626c2d04c8b50&)
![match email 2](https://cdn.discordapp.com/attachments/1204958185245515806/1217933501459075164/image.png?ex=6605d3f6&is=65f35ef6&hm=29475a358fccbe60ccc05e2181993f1f3ebcec03cb8a625746efdfcbb07c2676&)
The people you match with also receive emails.
![match email 3](https://media.discordapp.net/attachments/1204958185245515806/1217933820464992437/Screenshot_2024-03-14_at_1.34.06_PM.png?ex=6605d442&is=65f35f42&hm=2c387ae698aebe26b72eaf41b51ac04bae9acc265973705c9543b3a0c74df063&=&format=webp&quality=lossless&width=1410&height=434)

## 4. Manual Search 
* If you instead wish to search for matches manually, navigate to the "Ridershares" page via the navbar. 
* By default, it will display all matches, but you can filter based on your desired Source and Destination as well as filtering based on early or late departure times. 
* Changing any filtering / sorting criteria will automatically update the table
* Click the "Reset Filters / Sort" button to reset criteria to their default values which will display all entries. 
![ridesharers page](https://i.imgur.com/3sLlJfV.png)
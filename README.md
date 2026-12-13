# Notice-Rader
# Notice Radar

Team HACKSPHERE | AWS CodeQuest | Track 2: Notice Radar

## Problem
Deadlines and room changes get buried in WhatsApp groups, emails and notice boards. Students, class reps, club members and faculty miss them.

## Our solution
An admin pastes a notice, checks the audience and deadline, and approves it. Approved notices appear on a "radar" ranked by how soon the deadline is (red = 3 days or less, amber = within 7 days, green = later).

A person must approve every notice before it is saved, because dates can be read wrongly. We do not read private chats. Notices are pasted in by admins.

## AWS services used
- **AWS Lambda** (Python): saves and lists notices
- **Lambda Function URL**: public HTTPS endpoint for the web page
- **Amazon DynamoDB**: table `notices` stores each notice
- **Amazon S3**: bucket for uploaded notice files

## How it works
1. The web page (`index.html`) sends the notice to the Function URL.
2. Lambda (`lambda_function.py`) saves it to DynamoDB.
3. The page loads approved notices and shows them sorted by deadline on the radar.

## Run it
1. Open `index.html` in a browser.
2. Paste the Lambda Function URL into the box at the top and click **Save URL**.
3. Add a notice, click **Review notice**, then **Approve and save**.

## Files
- `index.html`: web page
- `lambda_function.py`: Lambda backend

## Demo
Video: ADD LINK HERE

## Next steps
- Amazon Bedrock to read a pasted notice and suggest the audience and deadline (a person still approves)
- EventBridge Scheduler to send dated reminders
- SES or SNS to alert only the groups a notice concerns
- Cognito for admin sign-in
- "Who has seen it" tracking for change alerts

## Team
Team HACKSPHERE (4 members)
---

## 📄 Project Documentation

For detailed information about our project, its features,
workflow, and proposed AWS architecture:

[View Notice Radar Documentation (PDF)](NOTICE%20RADAR.pdf)

## 🚀 Project Repository

[GitHub Repository](https://github.com/mitraaadrita2007-jpg/Notice-Rader)

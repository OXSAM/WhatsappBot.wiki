###1- Singup in cockroachlabs.cloud. 

Create an account. [SignUp](https://cockroachlabs.cloud/signup)
Create Cluster : 
Copy General Connection String (replace '' with your database password) 

###2 . [render.com](https://dashboard.render.com/)

Create an account https://dashboard.render.com/register?next=/

Click New, select PostgreSQL, Enter Name and click Create Database

Copy External Database URL

###3. [supabase.com](https://app.supabase.com/projects)
Create an account and Verify it. [signUp](https://app.supabase.com/sign-up)
Click new Project, Enter Name and Password (note this password)
Open the Project, Open settings, open Database, Cope "Connection string" and replace [YOUR-PASSWORD] with password from 
step 2
Change "Pool Mode" to Session. The replaced Connection string as DATABASE_URL
The copied URL is DATABASEURL. That You have enter as DATABASE_URL while [deploy](https://levanter-qr.vercel.app/koyeb)ing..
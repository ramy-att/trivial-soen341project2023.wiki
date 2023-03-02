# Sign Up

1. Navigate to sign up page 
2. Enter required information 
3. Press submit 
4. If user exists go to a. Else b
<p>
a. User gets saved to database and can now sign in </br>
b. Receive an error message in the form of an alert
</p>

# Sign In

1. Navigate to sign in page 
2. Enter required information 
3. Press submit 
4. If user exists go to a. otherwise go to b.
<p>
a. user gets logged in by returning token and saving it locally. Redirect user to home page <br/> b. user receives an error message in the form of an alert 
</p>

# Edit profile

1. Navigate to the edit profile page 
2. Update the required information
3. Data gets processed in the backend and changes are shown in the db
4. User stays logged in with new information (new token)

# Applying to postings as a student:

1. Navigate to postings page 
2. Choose position from the table and press apply 
3. Redirected to postings page 
4. Press apply in the top right 
5. Can submit resume, transcript, cover letter 
6. When at least the resume is submitted save the application and return a success message (error if doesn’t work)
# Study-Hub Design

## Purpose : Making this project as a way to get comfortable and learn aboout cloud. To practice Building a deploying a multi-tier project on AWS. Not  intended for real users yet.

## Users : A student who wants to find proper material for his prep
	   A student who uploads the pdfs

## v1 Features : 
 	   1. Signup/Log in
	   2. Upload a PDF(note or PYQs)
 	   3. List,Search and Filter
           4. Download and Save
           5. My Library : Saved + Uploaded
## Later (v2) :
	   1. Karma and Ratings
	   2. Type Out PYQs
	   3. Email Verification
           4. Report
           5. Profile Page with Karma tag


## Pages (Rough Layout) : 
	   1. Sign up/ Login : A simple Form
	   2. Dashboard : A search bar at top, Filter Chips(Notes/PYQs, Subject, Year), and a list of result card below
	   3. Upload : A form with title, type(Note or PYQs), Subject, Year & a file picker
           4. My Library : Two Tabs : Saved and My Uploads 
	   5: Result : Title, Subject, Uploader Name and a Download and Save Button
## Data :
	1. users : id ,name ,email , password_hash, stream, year, created_at
	2. documents : id, uploaderID, title, type(note or PYQs), subject, stream, year, file_path, uploaded_at , download_count
	3. saves : user_id, document_id,saved_at

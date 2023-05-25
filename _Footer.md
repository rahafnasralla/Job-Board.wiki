# Overview:
The primary focus of this project is to develop a back-end job, which will allow users to interact with the job board platform through API calls, where employers can post jobs on the platform and this enables users to search for and apply for the right job through this platform.
# Technologies 
* SQL : backend language
* Postman : will be used to interact with the API and to send requests, inspect responses, and validate the functionality of your API.
* Node js 
# Packages :
1. MySQL
2. multer: We will use it to upload files like cv 
3. jsonwebtoken : We will use it for the authorization process
# Usage and features:
The main features of the API include:
1. Job Listings: You will implement the ability to create, update, retrieve, and delete job listings. This feature enables employers and recruiters to post job opportunities on the platform.
2. Job Search Functionality: Users will be able to search for job listings based on various criteria, such as keywords, location, job category, or company. Implementing efficient search algorithms will ensure that users can find relevant job opportunities quickly.
3. Application Submission: The API will support the submission of job applications. Applicants will be able to apply for specific job listings by providing their relevant information and documents.

In addition to these core features, we have created:

4. Registration feature: Before searching for a job through the platform, the user must first have an account on the platform by filling in the following information: username, password, phone, and email.

5. Login feature: To log in, the user must enter the username and password.


# API documentation :
* [http://localhost:3000/api/jobs](http://localhost:3000/api/jobs?fbclid=IwAR0tKKpINY6_4GTdIBAZNXSisJpmXwmA-yPq7XLGPBwUHPXxKPvgdgOVQMc) : Shows all available jobs in detail
* [http://localhost:3000/api/job/:id](http://localhost:3000/api/job/:id?fbclid=IwAR157BBmIUb_oNiDyXDuuX959arDAFMttpC9G6qhMSwj2a5m93zOyNf_C6E) : Shows job details with given ID
* [http://localhost:3000/api/jobtitle/:title](http://localhost:3000/api/jobtitle/:title?fbclid=IwAR1jJJ_d1zi6Dm1WiMTExdmrUGvoR9-_cbU4HESXXLPOgGT4WvPKuTy9J7s) : Shows details of all jobs with a given title
* [http://localhost:3000/api/companyjobs/:company](http://localhost:3000/api/companyjobs/:company?fbclid=IwAR3qszen-UMPRUqft5FBCXAV2dGTaxxpZoIVmOTLC4qKJyWlNndicz3n2mc) : Shows company and its jobs
* [http://localhost:3000/api/joblocation/:location](http://localhost:3000/api/joblocation/:location?fbclid=IwAR1TRS1GK_mRjLJsSelU-yMecOIz3QC6gE4o198ZjQGYUbNCJ4dgvuZa8Xg) : Shows jobs for each location
 * [http://localhost:3000/api/addjob](http://localhost:3000/api/addjob?fbclid=IwAR05SBzQIEPEvo8tkuNopW7DV8mlRg_KLNi97ip12drO-zmwmB7wxtqq9mI) : Business owners can add a job 
* [http://localhost:3000/api/updatejob/:id](http://localhost:3000/api/updatejob/:id?fbclid=IwAR3qszen-UMPRUqft5FBCXAV2dGTaxxpZoIVmOTLC4qKJyWlNndicz3n2mc) :  Business owners can Update on a job with a specific ID 
* [http://localhost:3000/api/deletejob/:id](http://localhost:3000/api/deletejob/:id?fbclid=IwAR16jN3IqOF1XsWTPu1kDWH6liEsEw8gxWXfHJstiIH7Sdr9uA5uzwcpvV4) : Business owners can Delete a job with a specific ID 
* [http://localhost:3000/signin](http://localhost:3000/signin?fbclid=IwAR33bmdp-x4opIfRzSNZqqwG4W_WXHg0U7GOpaMDhbj8L1PasVl0gEE2gJA) : Allows the user to sign in
* [http://localhost:3000/signup](http://localhost:3000/signup?fbclid=IwAR2cQ4O9Fs9OhV23oZlsSerGRwXwoCF6UBkrCi6zuTc6BzVTgL0bsdOeeJM) : Allows the user  to sign up 
* [http://localhost:3000/application/submit](http://localhost:3000/application/submit?fbclid=IwAR2YRc6rBLbqJUgEwWW07d2zzs4-FbHlh6q2mvw5zmvfJny7sym2rL536vM) : Allows the user to submit a job application


# DataBase :
## Tables
![344740201_1030101918366919_3860894290779279806_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/ec593830-eb5f-466e-9e44-d2b9381a522e)
![344773210_3659489844269943_5405690496974570919_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/ecb12f4d-e6e5-4f97-86c9-2fe16baf104f)
![343768403_2331200547052004_2823435334748579227_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/02af6fe6-47a5-407a-84c8-afe8b2969a63)

# Examples of the Requests that we made (testing):
![343398864_468203492170322_408177107639154305_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/b2160415-063b-48b4-93c2-edda64bda6f7)
![343377963_784326976674345_2952408171215799212_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/4fe35500-2b00-40d6-9c5e-f3cfed5da9a1)

Note: The image below shows the "failed to authentication token" This is because the token has expired, because you can't log in for more than an hour, according to our code

![343732972_934202404520239_4166320647144967609_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/290d0d3e-9f67-4607-b7db-f86e82cc79ed)
![343738809_904580510622300_7599800998277025810_n](https://github.com/rahafnasralla/Job-Board/assets/110351326/a21d70e9-0e38-4a98-ab0c-af85309927d8)

# External API : 

we used the companiesAPI  https://www.thecompaniesapi.com/api/  to fetch companies data.

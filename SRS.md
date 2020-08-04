# Chapter 1
## Introduction
Now, we are facing a pandemic situation due to the novel Coronavirus (COVID -19).In this tough
time, it is very risky to go outside and see a doctor for health issues even if it is not for coronavirus.A remote
meeting would be beneficial for both doctors and patients in this situation. And hospitals can be the medium
by which they can reach for each other. So, a hospital management system would be could be the solution for
hospitals, doctors, and patients. We have to make a system where all these three parties can meet their health-related needs. 

## 1.1 Purpose  

Our main target is to create such a website-based system that will create a platform where patients can easily
get treatment without any hassle and risk of going outside in this pandemic situation. We are trying to bring the
hospital into a patient's device where he/she can get most of the services he/she usually gets when physically
present in the hospital. Hospital authority will be in control of the whole system.  

## 1.2 Intended Audience

The Hospital Management System (HMS) is designed for any Hospital to provide a virtual place to carry out their service alongside its existing manual, paper-based system. It is also designed in such a way where a user/patient can easily navigate through the various features of this system to get their desired service. These services are to be provided in an efficient, cost-effective manner, with the goal of reducing the time and resources currently required for such tasks.The intended audience of this SRS would-be patient and specific employees like manager and Receptionist,
consultants and System operators of the hospital with the objective to refer and analyze the information This
the system is intended also for  

* **Development team**

* **The project manager**

* **Project tester**

* **And a documentation writer.**   


## 1.3 Intended Use  

**Developers**   

Developers who will able to review this system and find out the project's drawbacks and place for improvement.--- Developers are responsible for the design and maintenance of software programs for any operating systems or applications, such as word processing or database management systems. Developers create
software programs customized for a specific organization, or software that is suitable for a wide variety of
consumers or business users.  

**Testers**  

Testing is a critical part of the development process. Test programs to ensure that they meet the
requirements of the specification and that they are free of errors, known as bugs. Developers test the programs
by entering data and trying out all program functions. They may also ask users to try test versions of programs
to ensure that they are easy to use.  

**Users**    

At last, users can use this application and give their valuable feedback to us.   



## 1.4 Product Scope   
 
This Hospital management system is created for the hospital to provide them with a virtual place where they can provide their service to the general people. Using this system will be beneficial for both the hospital and patients. It also has many unique and attractive features that will attract a user to this system and make them stay with system over another similar system. The main features are :  
* **Easy registration**
* **Information/help Desk**
* **Searching Doctor by doctor's name/disease name/tags**
* **Downloadable prescription prescribed by doctors**
  



--------------------------------------------------
The scope of production management can be considered from the point of view of both strategic decisions
influencing the production system and at the operation level. This system will be used in any hospital, clinic
, pathology lab to get information from patient and to storing data for future usage. The strategic level
decisions are mainly concerned with the design of product and production system. . No one will be deprived
from treatment. We could gathered information how many we are serving people properly and how we get
response from them. Is it increasing or decreasing and how we making more profit after giving them best
treatment. This analysis will help use for production. We will give patient treatment though in hospital or
patient house and also on telephone. The scope of production management can be considered from the point of
view of both strategic decisions influencing the production system and at the operation level. This system will
be used in any hospital, clinic , pathology lab to get information from patient and to storing data for future
usage. The strategic level decisions are mainly concerned with the design of product and production system.
Due to this pandemic situation chances are high from both perspective. We are basically building this website
for popularity and making business due to see COVID19 situation gave this idea. This will undoubtedly helpful
for people and profitable for s. Discipline gives anyone success and this idea is based on discipline. We could
maintain social distance so safety will automatically maintained for both doctors and patients. No one will be
deprived from treatment. We could gathered information how many we are serving people properly and how
we get response from them. Is it increasing or decreasing and how we making more profit after giving them
best treatment. This analysis will help use for production. We will give patient treatment though in hospital
or patient house and also on telephone.
4
Chapter 2
Chapter 2
2.1 User Classes and Characteristics
The entire project mainly consists of 3 modules, which are
• Admin module
• User module
• Doctor module
} Admin module:
• Dashboard: In this section, admin can view the Patients, Doctors, Appointments and New queries.
• Doctors: In this section, admin can add doctor’s specialisation and mange doctors (Add/Update).
• Users: In this section, admin can view users detail(who take online appointment) and also have right to
delete irrelevant user.
• Patients: In this section, admin can view patient’s details.
• Appointment History: In this section, admin can view appointment history.
• Contact us Queries: In this section, admin can view queries which are send by users.
• Doctor Session Logs: In this section, admin can see login and logout time of doctor.
• User Session Logs: In this section, admin can see login and logout time of user.
• Reports: In this section, admin can view reports of patients in particular periods.
• Patient Search: In this section, admin can search patient with the help of patient name and mobile number.
Admin can also change his/her own password.
User module (patient):
• Dashboard: In this section, patients can view the his/her profile, Appointments and Book Appointment.
• Book Appointment: In this section, Patient can book his/her appointment.
• Appointment History: In this section, Patients can see his/her own appointment history.
• Medical History: In this section, Patients can see his/her own appointment history.
User can update his/her profile, change the password and recover the password.
Doctor module:
• Dashboard: In this section, doctor can view his/her own profile and online appointments.
• Appointment History: In this section, Doctor can see patient’s appointment history.
Chapter 2: Chapter 2 5
• Patients: In this section, doctor can manage patients (Add/Update).
• Search: In this section, doctor can search patient with the help of patient name and mobile number.
Doctor can also update his profile, change the password and recover the password.
2.2 User Needs
Administration of the hospital will use the admin module to check out all the information about doctors and
patients. They will also connect with the people through this module.
Patient will need to take appointment to visit doctor. For this they will use booking appointment. For
checking previous medical history patient will use medical history function.
To check patients’ appointment doctor will use appointment history.
In case of any information about patient doctor will use search.
2.3 Operating Environment
Hospital Management System is a web application for the hospital which manages doctors and patients. In
this project, we will use PHP and MySQL database.
Operating environment of this project is listed below:
Technology Implemented : Apache Server
Language Used: PHP 5.62 (Developed in Core PI-IF))
Database: My SQL
User Interface Design: HTML, AJAX, JQUERY, JAVASCRIPT
Web Browser: Mozilla, Google Chrome, IE8,OPERA
Software: XAMPP Server
This web app can be accessed through desktop and smartphones.
2.4 Constraints
Design Constraints
Must be easy enough to operate
All features must work in every browser and also the interface should be the same in every browser.
Technical Constraints
User must be 16+
Users must use a browser that supports JavaScripts.
Time Constraints
Chapter 2: Chapter 2 6
Project should be done before the time limit.
2.5 Assumptions
1. User knows English.
2. Users have internet service enabled devices.
3.User have basic computer/mobile skills
4. Administration has people who are capable of taking care of the system.
7
Chapter 3
Chapter 3
3.1 Functional Requirements
As a patient
I want to check doctor visiting time, bad availability, number of ICU availability, returning lab report time,
and total cost of treatment
So that,
I can get idea whether my requirement is available or not.
Confirmation/Acceptance:
• User has to put a contract phone number to confirm doctors availability.
• User can find number of bad availability and ICU availability.
• User can calculate the total cost of treatment.
• User can know the delivery of lab report time.
As a Doctor
I want to know the patient situation, operation time, getting salary confirmation information.
So that, I can get idea about this.
Confirmation/Acceptance:
• User can see the past record of patients.
• User will know the operation time before one hour.
• User can check hissalary information.
As a user
I want to search doctors.
Confirmation:
•User can search a particular doctor by his/her name.
Chapter 3: Chapter 3 8
• User can search for doctors by entering the disease’s name/tag /speciality .
• User can also see the rating of the doctors in the search result
As a user
I want
to rate a doctor service or report him if needed.
Confirmation:
• User can rate a doctor service after a successful meeting with doctors
• User can post a review on doctor’s service
• If needed user can report on a doctor services with details.
As a Authority
I want to check Hopital Staff’s entry and exit time, their assigning department, their avaibility , how many
hours they are working on if there any one working on extra time or double shift.I need to know every staffs
total off day according to reserved holidays if anyone took extra off days then i need to cut off their salary.
I need to know about my extra staff so that i could assign them with absent staff who didn’t show up for
unavoidable situation . So that, I can get idea whether my requirement is available or not.
Confirmation/Acceptance:
• Entry and Exit time of every staff and their extra working period and absent time .
• User can see extra doctors list and can assign them work.
• User can see absent staff list and extra staff list.
• User can assign their work and can see their worked on department list.
User can see saff’s are getting early bonus and festive bonus
User can know the staff’s reguular salary and extra salary for overtime duty.
As a Staff
I want to know my total working hours, how many extra time period i worked on, my working progress and
my changing department , my off time, holidays and getting salary information, festive bonus, information
about cut off salary if i took too many off days.I want to know how will i improve my work and got extra
bonus from authority. So that, I can get idea about this.
Confirmation/Acceptance:
• User can see the past record duty time and get information their absent time.
• User will know the shifting duty information before one day .
• User can check Regular work time and Extra work time.
Chapter 3: Chapter 3 9
As a Admin
I want to Add/delete/remove doctors and users.
So that, i can see total number of doctors, also can specialised them and remove irrelevant users.
Confirmation/ Acceptance .
Admin can see doctor on Admin Dashboard by login to Admin module.
Admin can find three option add doctor, specialised doctor, manage doctor
By clicking on add doctor admin can see doctors’ list and can add/ specialised them .
Admin can also check patient list and remove irrelevant patients from manage user.
As a User
I want to book an appointment So that, i can check my appointment time and can see the availability of
doctors
Confirmation/ Acceptance
Patient can sing in their account from patient dashboard .
On patient dashboard they can book appointment according to their choice of doctor/ departments.
Patient can also adjust their preferable time .
3.2 Non Functional Requirements
Performance requirements
Since this product is web based, this performs best when the user has a fast internet and medium/high
configuration device. Moreover, the performance of our software is at its best when the database is regularly
archived and ensures protection from any virus.
Safety Requirements
We tried to limit the common error made by the user. E.g., users will be asked for confirmation when
they try to delete something. Users can confirm the command or cancel the command.
Security
Users are required to enter an individual username and password when accessing the software. The password is required to be 8 characters long to ensure protection.
Quality Attributes
- A reliable source for treatment
- A secure platform that ensure the security of user data
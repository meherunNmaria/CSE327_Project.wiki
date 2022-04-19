# Software Requirements Specification (SRS)

## 1.	Introduction:
People feel confined and terrified in the present period of the threats of traffic accidents. Some known and undiscovered endemics that required immediate treatment are being delayed in Bangladesh. Consequently, every country's patient rescue system should be maintained and well-trained in order to ensure the prosperity of human beings and to prevent deaths caused by delays in relief efforts. As a result, our first priority is to enhance the ambulance service system by developing an Android application to aid in the relief process. Through the ambulance service application, it will allow all of the rescue centres to be on one staging area.

### 1.1	Purpose: 
The main purpose of this app is to provide emergency ambulances with one click. It will provide a user-friendly place. In modern technology, there is a successful dynamic platform that provides on-demand transportation. However, we can’t observe any efficacious app available for phone users in Bangladesh, which helps them to apply for an ambulance. 

### 1.2	Intended Audience: 
Though the app can be used for all general people the main intended audiences are those who are in need of an emergency ambulance to save a life. 

### 1.3	Intended Use:  
The app will be used for taking emergency patients to the nearby hospitals as fast as possible by confirming a request for an ambulance.


### 1.4	Product Scope: 
This app is basically an open-source online emergency ambulance service. With this app, anyone can look up or call for an ambulance in an emergency. This app has no central management office so this app will run in all cities. The advancement to introduce open source app will increase its market value.

### 1.5 Risk Definitions:
The risk can occur when a person will falsely call an ambulance. This is like a false alarm. In this case, if the driver arrives there, he/she has to pay the fee otherwise he/she will be reported.

## 2. Overall Description:
       This app is to provide emergency ambulances with one click. This product is completely a new product.
This app contains a signup page (for new users), a login page (for existing users) and also a forgot password page to reset his/her password. After successfully login in/signup, the user will go to the home page where the system will ask him/her to set his/her pick-up location. Then the system will search for nearby hospitals. After that, the system will show a list of the nearest hospitals. From that list, the user can select a hospital and then the system will ask him/her to confirm the location. After confirming the location, the system will show the available ambulance with the fee. Following that, the system will show a map where the distance from the pick-up location to the hospital location will be visible, also the ambulance fee, estimated time and there will be an option for selecting the payment method (cash/bkash) and also the system will ask him/her for confirming the ride. If the user confirms the ride, then the map will show the live location of the driver, driver’s info with a name and contact no to call the driver, the ride info including pick-up location, destination and ambulance fee. Also, there will be an option for cancelling the ride if he/she wants. If the user cancels the ride, he will go back to the home page. 
Why are we building it?
In an emergency, manually arranging an ambulance can waste valuable time and deteriorate the victim’s state as it is a time-consuming process. The technology proposed here would allow users to quickly and simply book an ambulance through a one clicks application.
Who it’s for?
It's for those who are in need of an emergency ambulance to save a life.

### 2.1 User Classes and Characteristics:
        A user who is in need of an emergency ambulance to take his patient to the nearby hospital.	

### 2.2 User Needs:
       Our users are general people especially those who are in need of an emergency ambulance. Users will be able to create their accounts and use this app for calling an ambulance in emergence. User can set up their pick-up location so that the ambulance can arrive there. User can select a hospital where he/she wants/her patient to get treated. Users will be able to see the estimated time to get there and if it takes a long time to get there, he/she may not confirm the ride. Also, after confirming, the user can cancel the ride. 

### 2.3 Operating Environment:
• Ability to connect to the Wi-Fi or mobile network. 
• Device must have an android version. 
• The app will be developed using android studio. 
• Ability to take input from users.
• Functional on android only. 

### 2.4 Constraints:
• For login, email and password must be valid. 
• For sign up, details must be provided accordingly by the user.
• Without the internet, the app will not work.
• Android version must be needed.
• The app will not work on iOS devices. 

### 2.5 Assumptions:
• Each user must have an email and password.
• Users must signup/login to the system to call an ambulance.

## 3. Requirements
### 3.1 Functional Requirements:
•	Both drivers and riders should be able to continuously send out their current location
•	Search results should allow riders to see the nearby hospitals
•	Riders should be able to request an ambulance. They should also be able to cancel an ambulance after requesting but before boarding it.
•	We should be able to save the trip information.


1. As a user: Driver (Web application)
I want to register my vehicle in a web application.
So that, the mobile application can rent it and use it as an ambulance for emergency purposes.
•	A driver can use the web app to register their vehicle independently
•	The driver can register using ID, name, phone number
•	They also has to specify the type of service they would register their vehicle for.
•	The driver can mention if he’s currently working under a company/hospital.
•	He must include the License plate no. of his vehicle.
•	He has to provide his expected renumeration per kilometre 


2. As a user: Company (Web application)
I want to register my company’s vehicle in a web application.
So that, the mobile application can rent it and use it as an ambulance for emergency purposes.
•	A company can use the web app to register their vehicle independently.
•	The company has to register by using their company name, phone number and address.
•	The company can provide his expected renumeration per kilometre 


3. As a user: Hospital (Web application)
I want to register my Hospital’s ambulance in a web application.
So that, the mobile application can rent it and use it as an ambulance during emergency.
•	The hospital can use the web app to register their ambulance.
•	They can register by using the hospital name, phone number and address.
•	They can provide their expected renumeration for the ambulance per kilometre.

4. As a user: mobile application user
I want to book an ambulance online through the android application
So that, I don’t have to go through a tedious process of manually booking an ambulance during emergency.
Confirmation
•	User has to signup to access the application.
•	If the user completes signing up then they can use the email and password to login.
•	The user can confirm location of a hospital .
•	He/she can select the nearby hospital .
•	He/she can select the ride preferences.
•	He/she can cancel the ride if it’s required.




### 3.2 Non-Functional Requirements:
•	The system should be reliable. It should always be up and running.
•	The system should have high performance.









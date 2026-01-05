# Booking_Rest_API - Postman & Newman

## How to run this project
- Clone this project
- Open with Postman / Command Shell
- Run Command:  
```console 
newman run Rest_Booking_API.postman_collection.json -e Rest_Booking_API_ENV.postman_environment.json
```
- Run Command for Report: 
```console 
newman run Rest_Booking_API.postman_collection.json -e Rest_Booking_API_ENV.postman_environment.json -r cli,htmlextra
```

## Technology used:
- Postman
- Newman

## Prerequisite:
- Jdk
- Node.js
- Newman
- HTML Report Library

## Newman and Report Installation Process:
- Newman Install Command:
```console
npm install -g newman
```
- Newman HTML Report Install Command:
```console
npm install -g newman-reporter-htmlextra
```

## API Documentation:
- https://documenter.getpostman.com/view/17223164/2sBXVcmYu4

## Test case list:
1. ### Get Booking IDs
   	> In the test case, you need to validate the following field values:
   	1. > Status code

2. ### Create Booking
   	> Create Data Sets Using the Dynamic Random Variables and verify the following:
   	1. > Status coode
   	2. > Body string
   	3. > Content Type
   	4. > Respose time

3. ### (Get Booking) Verify Created Booking Details
	> In the test case, you need to validate the following field values:
 	1. > Status Code
 	2. > First Name
 	3. > Last Name
   	4. > Totalprice
   	5. > Depositpaid
   	6. > Checkin date
   	7. > Checkout date
   	8. > Json schema

4. ### Token Generator
	> In the test case, you need to validate the following field values:
 	1. > Status Code
    	2. > Check if the token is present

5. ### Update Partial Booking
	> In the test case, you need to validate the following field values:
 	1. > Status code
     
6. ### (Get partial updated Booking) Verify partial updated Booking Details
	> In the test case, you need to validate the following field values:
 	1. > Status Code
 	2. > First Name
 	3. > Last Name
 	4. > Totalprice
	5. > Depositpaid

7. ### Update Full Booking
   	> Create Data Sets Using the Dynamic Random Variables and verify the following:
 	1. > Status coode
   	2. > Body string
  	3. > Content Type
  	4. > Respose time
     
8. ### (Get fully updated Booking) Verify fully updated Booking Details
	> In the test case, you need to validate the following field values:
 	1. > Status Code
 	2. > First Name
 	3. > Last Name
   	4. > Totalprice
   	5. > Depositpaid
  	6. > Checkin date
   	7. > Checkout date
  	8. > Json schema

9. ### Delete Booking
	> In the test case, you need to validate the following field values:
 	1. > Status code
	2. > Message.
    
##   Negative test case

10. ### Get booking details invalid ID
    > In the test case, you need to validate the following field values:
 	1. > Status code

12. ### Create booking invalid character
	> In the test case, you need to validate the following field values:
 	1. > Status code

## Newman Report Summary:

<img width="898" height="911" alt="newman-summary" src="https://github.com/user-attachments/assets/eb7add57-1d91-4dfb-8138-bb572a2dd280" />

<img width="895" height="896" alt="newman-summary2" src="https://github.com/user-attachments/assets/2b68bc95-163f-4af5-b5cb-983b5c72df3f" />


## Performance Test using Postman

   > Virtual User: 100,
   > Duration: 300 Seconds,
   > Ramp up period: 70 Seconds 

### Performance graph

<img width="1917" height="994" alt="performance-summary" src="https://github.com/user-attachments/assets/68224f0a-0eb6-4e72-9024-91ce053b7704" />

### Performance details for total duration 

<img width="1919" height="844" alt="total-duration-performance-summary" src="https://github.com/user-attachments/assets/0fd685a2-e3d9-4b38-b7a0-b70e10a5bbc9" />


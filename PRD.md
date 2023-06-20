# Introduction
This system will provide customers with a user-friendly platform to rent cars for various purposes, such as vacations, business trips, and daily commuting. The system aims to deliver a seamless and enjoyable experience for customers and administrators.

# Objective
Our objective is to develop a comprehensive rent car aggregator web app that seamlessly connects users with a vast selection of rental cars worldwide, offered by various car rental companies. The application will provide a range of features including intuitive car exploration, an efficient booking process, a seamless coupon application, and convenient car delivery options.

# Scope
* Car providers
* Car tenants
* User management
* Payment
* Notification

# User Personas
* Car Provider: it is responsible for supplying cars for rentals 
* Client: the person who is looking for a rental car in a particular region that fits their requirements based on (rating, price, insurance, availability dates, ...etc)
* Admin: responsible for User management and system configuration system analysis 

# Functional Requirements
## Client
* As a client I want to be able to register
* As a client I want to be able to log in
* As a client I want to be able to explore cars in the system
* As a client I want to be able to explore rental car shops/providers
* As a client I want to be able to see car information
* As a client I want to be able to search for cars
* As a client I want to be able to book a car
* As a client I want to be able to pay my booking fees
* As a client I want to be able to apply coupons
* As a client I want to be able to rate and write a review for a car provider

## Car Provider
* As a Car Provider I want to be able to add my cars to the system
* As a Car Provider I want to be able to upload my car's information through an Excel sheet
* As a Car Provider I want to be able to pay to be as top as possible in the search
* As a Car Provider I want to be able to generate coupons for limited uses or timeframe 
* As a Car Provider I want to be able to enable/disable my coupons
* As a Car Provider I want to be able to change my car's availability for renting
* As a Car Provider I want to be able to search through my cars

## Admin
* As an Admin I want to be able to enable/disable users (car providers or clients)
* As an Admin I want to be able to see how many clients register in the system
* As an Admin I want to be able to see how many car providers register in the system
* As an Admin I want to be able to see car providers' profile
* As an Admin I want to be able to see clients' profile

## System
* As a system I want the guest users to be able to explore and search for cars
* As a system I want the users to search on the following categories (region, company, type, model, price, production year, rating)
* As a system I want to be able to send a notification to car providers and clients

# Non-Functional Requirements
* Observability: Logging, Monitoring, Alerting through Slack or discord
* The API should be secure and protect against common web attacks
* Auditing
* The API should have a response time of less than 500ms
* Rest docs swagger/open-API
* High availability: 99.0 %
* RPO (Recovery point objective) - 2 days, RTO (Recovery time objective) - 2 days
* Error handling
* Database Migration
* Testing

# API design
## User
* GET: api/v1/users
* GET: api/v1/users/{id}
* PUT: api/v1/users/{id}
* DELETE: api/v1/users/{id}
* GET: api/v1/users/{id}/cars
* GET: api/v1/users/{id}/cars/{carId}

## Car-Provider
* GET: api/v1/car-providers
* GET: api/v1/car-providers/{id}
* PUT: api/v1/car-providers/{id}
* POST: api/v1/car-providers
* DELETE: api/v1/car-providers/{id}

## Coupon
* GET: api/v1/coupons
* GET: api/v1/coupons/{id}
* DELETE: api/v1/coupons/{id}
* POST: api/v1/coupons/create
* PUT: api/v1/coupons/{id}/invalidate
* PUT: api/v1/coupons/{id}/prolongate


## Registration
* POST: api/v1/registrations/users
* POST: api/v1/registrations/car-providers



# Diagrams
## ERD
**Link**: https://dbdiagram.io/d/647c9bcf722eb774945c6b83

![Car Rentals](https://github.com/amigoscode/cohort-2-c/assets/46419822/daef417a-717d-4e71-8fb4-0e238f8abc54)





 






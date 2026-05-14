# PATIENT APPIONTMENT MANAGEMENT ANALYTICS

## Overview:
This project figures out the appiontment problems with healthpulse clinic.the goal is to optimize scheduling, reduce no show rate and identify peak times

## Core Business Problem
1. poor scheduling
2. high no show rate above 10%
3. conjection of patient during a specific time

## Stake Holders:
doctors\
hospital management

## Dataset Information:
|data Sheet                        | Description                                     |
|-----------------------------|-------------------------------------------------|
|Appointment logs             | patient appointment schedules                   |
|Patient demographics         | patient health information and contact details  |
|Doctor schedules             | doctors qualification and days of office        |

## Tools Used:
Excel, Power query Edictor, Power bi

## Data Cleaning:
> Removed duplicated rows\
> Coverted dates formate from yyyy-dd-mm (2025-10-05) to dd-mm-yyyy(10-05-2025)\
> Separeted time from date\
> Extracted age from date of birth in patient demographics data\
> Added age column and gender column from Patient demographics to Appointment logs

## Analysis:
the analysis focused on:\
> To determine the hours and days for peak appoinment\
> To find the ratio of different appointment types\
> To determine the relationship between appiontment type and appointment status\
> To determine the relationship between age group and appointment status

##key insight:
1. Monday, wednesday and saturday are peak appoinment days in general but this can differ based on year
2. patient scheduled appointment between 10am to 11am and 3pm more than other time and but however comes in for appointment on average during all time<img width="517" height="238" alt="image" src="https://github.com/user-attachments/assets/483a19b9-7dfd-42c3-a68e-aaea9bd51729" />
3. Appointment cancellation is high at noon between 11am and 1pm<img width="529" height="277" alt="image" src="https://github.com/user-attachments/assets/d8af8d79-66af-4851-bf3d-d05c8c9c4a25" />


dashboard
recommendation
conclusion

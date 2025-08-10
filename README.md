## Medical Appointment No Shows Dataset Analysis 


- This project presents an Excel visualization for analyzing the Medical Appointment No Shows  [Dataset](https://www.kaggle.com/datasets/joniarroba/noshowappointments?select=KaggleV2-May-2016.csv) from Kaggle. 
---

### Project Overview

- **Goal**: Analyze the Medical Appointment No Shows Dataset using visuals in Excel. 
---

### Dashboards Created:


- The first dashboard shows the Number of distinct Patients by Gender, where the number of females exceeds the number of males. The largest number of Patients belongs to the Older Middle-Aged Group, while the teenage group is the smallest one. 20% of Patients have hypertension, 4413 patients have Diabetes, and 2% of patients (1506) are Alcoholics.
There are also a number of handicapped persons, the value reaches 1025 patients. 2, 3, and 4 labels are present on the column chart, which can mean the inconsistency in data, or there are other possible labels, except false and true.



![dashboard_1](dashboards/dashboard_1.jpg "A dashboard 1.") 


-  The second dashboard displays the information about the Top 20 patient IDs that made the largest number of Appointments, and the patients who skipped the largest number of Appointments. Considering the distribution of No-Show appointments by Age Groups, teenagers and young adults are the least responsible persons with the largest percentage of No-Show appointments. Seniors are the group that shows the lowest percentage of No-shows (21%).



![dashboard_2](dashboards/dashboard_2.jpg "A dashboard 2.")
 

- The third dashboard provides a visual for investigating the correlation between the number of Scheduled and Visited Appointments. We can see that a positive correlation in general, because the number of No-shows increases with the Total number of Scheduled Appointments. But we can also see the points that are still on the lower Y-axis labels. So there is present a dependency from another characteristics. Also, to conclude, there is a larger probability of No-Shows for the non-regular customers, while the patients with more than 25 appointments have a lower percentage of No-Shows.

Analysis of SMS-received characteristic has shown that only 32% of patients received SMS, which definitely should be taken into consideration. But the receiving of SMS does not mean the Appointment visit, because 38% of all patients who saw SMS still skipped the Appointment, while only 20% of patients who did not see a notification SMS demonstrate No-show.

Scholarship is provided for the 10861 patients. Comparing the Scholarship status, patients with active Scholarship have 23% of No-shows, while another category without Scholarship - 19%.
 


![dashboard_3](dashboards/dashboard_3.jpg "A dashboard 3.") 



-  The next dashboard is provided to demonstrate the dependency of dates on Top days and Months for Scheduling Appointments, No-Shows, peak hours when the patients register for an Appointment, and the time in days between a call/registration and Actual Date of Appointment.

In May, there was the largest number of Appointments, but it should be taken into account that the dataset does not contain the full data for April and June. Monday, Tuesday and Wednesday are the most popular days for Appointments.

To unveil the peak hours when Patients reach the Medical facility to make an Appointment, a column chart is created. We can see that at 7 a.m. and 8 a.m., there is an increased influx of people.

A critical decline in the number of appointments can be seen for May 14 (maybe it was a Weekend or facilities in several Neighbourhoods may not work).

The chart with Difference in days between the Schedule Call/Registration and the Appointment shows that patients most often make a call on the same day. But there are also cases when the difference reaches nearly half a year (maybe for a very busy and popular doctors). 


![dashboard_4](dashboards/dashboard_4.jpg "A dashboard 4.")
 


- The fifth dashboard presents the Number of All Appointments and No-show Appointments per Neighbourhood, with the slicer provided to choose the needed names and compare values.


![dashboard_5](dashboards/dashboard_5.jpg "A dashboard 5.") 



---


## Setup Instructions

### Clone this Repository
```bash
git remote add origin https://github.com/marianaprytula/Medical_Appointment_No_Shows_Analysis.git
```

Open KaggleV2-May-2016_processed.xlsx file.
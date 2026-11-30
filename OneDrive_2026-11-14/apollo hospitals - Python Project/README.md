# Apollo-EDA-Analysis

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of Apollo Hospitals appointment data to understand appointment trends, patient engagement, appointment outcomes and financial performance using Python.

## Tools & Technologies 
- Python
- Pandas
- Numpy
- Matplotlib
- Seaborn
- Visual Studio Code (VS Code)

## Analysis & Business Insights 

### 1. Appointment Value Trend:
![Monthly Appointment Trend](Charts/Monthly_Appointment_Trend.png)

### Business Insights:
- Appointment volume fluctuates throughout the year from 2022 to 2024.
- Appointment numbers generally decrease during the middle months.
- A recovery in appointment volume can be observed towards the end of the year.

### Recommendations:
- The hospital should analyze the reasons behind mid-year declines and introduce patient engagement compaigns to increase booking during low-demand months.

![Quarterly Appointment Trend](Charts/Quarterly_Appointment_Trend.png)

### Business Insights:
- Q4 records the highest appointment volume across all three years.
- Q3 generally shows lower appointment volume compared to other quarters.
- Appointment volume increases again in Q4, indicating a recurring seasonal pattern.

### Recommendations:
- The hospital should prepare additional staff and resources during Q4 to manage higher patient demand. Special compaigns can be introduced during Q3 to improve appointment bookings.


### 2. Appointment Outcome Split:
!['Appointment Status Distribution](Charts/Appointment_Status_Distribution.png)

### Business Insights:
1. 73.7% of appointments were completed successfully.
2. 15.4% of appointments resulted in no-shows.
3. 7.7% of appointments were cancelled.
4. only 3.1% of appointments are scheduled.

### Recommendations:
1. Send SMS and WhatsApp reminders to reduce no-shows.
2. Introduce follow-up calls before scheduled appointments.
3. Provide easy rescheduling options to reduce cancellations.
4. Monitor appointment status regularly to improve patient attendance.


### 3. Booking Channel Mix:
!['Booking Channel Distribution'](Charts/Booking_Channel_Distribution.png)

### Business Insights:
- Apollo App is the most reminder popular booking channel with approximately 34,000 appointments.
- Website is the second most popular channel with approximately 19,000 appointments.
- Cell Centre and Walk-in channels contribute moderate bookings.
- Partner App has the lowest number of appointments.

### Recommendations:
- Improve the Apollo App user experience.
- Optimize the website booking process.
- Promote Partner App bookings through special offers.
- Improve awareness of different booking channels.


### 4. Specialty:

### Business Insights:
- Psychiatry has the highest no-show rate (24.5%), followed by Dermatology (21.3%) and ENT (19.0%).
- Neurology has the lowest rate (10.7%), so attendance varies by about 13.8 points across specialties.
- General Physician has an average rate (15.5%) but the most no-shows in absolute terms (3049).

### Recommendations:
- Focus reminders on Psychiatry, Dermatology and ENT.
- Consider limited overbooking in these for high-risk specialties.
- Track specialty-wise no-show rates monthly.

### Cities:
!['No Show Rate by City'](Charts/City_No_Show_Rate.png)

### Business Insights:
- Lucknow has the highest no-show rate (17.2%), followed by Mumbai (17.0%), Delhi (16.9%) and Bhopal (16.8%).
- Pune has the lowest no-show rate (13.3%), followed by Indore (14.1%) and Coimbatore (14.2%).
- The gap between the highest and lowest city is only about 3.9 percentage points, much smaller than the gap across specialties (13.8 points), so city is a weaker driver of no-shows than specialty.
- Delhi (1,754) and Mumbai (1,659) have the most no-shows in absolute terms, together about 29% of all no-shows, because they are the largest cities by volume.
### Recommendations:
- Focus reminder and engagement campaigns on Delhi and Mumbai first, since they combine high rates with the largest volume.
- Run targeted confirmation compaigns in Lucknow and Bhopal, which have high rates on smaller volumes.
- Investigate local factors (travel time, traffic, clinic access) behind missed appointments in high no-show cities.
- Study attendance practices in Pune, Indore and Coimbatore and replicate them in other cities.


### 5. Booking Lead Time
!['Booking Lead Time](Charts/Lead_Time_No_Show_Rate.png)

### Business Insights:
- No-Show rate rises steadily with booking lead time, from about 13.4% (0-2 days) to 19.6% (16-30 days), a gap of about 6.2 percentage points.
- The biggest jump is between the 3-7 day (15.7%) and 8-15 day (18.3%) groups, after which the rise slows down.
- Longer gaps between booking and visit make patients more likely to forget or change plans.

### Recommendations:
- Send extra reminders for bookings made 8+ days ahead.
- Ask for confirmation on long-lead booking and release unconfirmed slots.
- Consider limited overbooking only far-in-advance slots.


### 6. Evening Slots, Weekends and Long Lead Bookings

### Business Insights:
- Evening Slots (18:00 onwards) have a no-show rate of about 20.2%, compared with about 13.1% for mid-morning slots.
- Weekend appointments have a higher no-show rate (18.7%) than weekday appointments (14.8%). Weekends make up about 29% of appointments but 34% of all no-shows.
- No-Show rate rises with booking lead time, from 13.4% for 0-2 day booking to 19.6% for 16-30 day bookings.

### Recommendations:
- Send extra reminders for evening, weekend and long-lead bookings .
- Consider limited overbooking in evening slots.
- Offer morning slots to patients with a history of no-shows.


### 7. Appointment Types:
!['No Show Rate by Appointment Type'](Charts/Appointment_Type_No_Show_Rate.png)

### Business Insights:
- Home visits carry the highest no-show risk (26.2%), followed by video consults (21.2%), while in-clinic appointments are the lowest (12.2%). 
- Walk-In has the highest no-show rate (20.9%), followed by Partner App (18.1) and Website (17.2%).
- Call Centre (15.2%) and Apollo App (14.2%) have the lowest no-show rates, suggesting that app-based and assisted bookings lead to better attendance.
### Recommendations:
- Add confirmation calls and extra reminders for home visits and video consults.
- Consider a confirmation step or small booking deposit for home visits.
- Review the Walk-In and Partner App booking floes, and encourage patients to book through the Apollo App.
- Use the reminder and follow-up practices of the Call Centre and Apollo App as a model for other channels.


### 8. Reminder Effectiveness:

### Business Insights:
- Patients with no reminder have the highest no-show rate (30.2%).
- SMS + Whatsapp + Call reduces no-shows the most (11.4%), a reduction of 62.2% compared with no reminder.
- SMS + Whatsapp reduces no-shows by 55.2% (13.5%), and SMS only by 46.1% (16.3%).
- Every monitor type helps, and adding more channels gives a bigger reduction.

### Recommendations:
- Make sure every patients receives at least one reminder.
- Upgrade SMS-only patients to SMS + Whatsapp.
- Use SMS + Whatsapp + Call for high-risk bookings such as home visits, evening slots and long-;ead appointments.


### 9. Prior No-Show History:

### Business Insights:
- Prior no-show history clearly predicts future no-shows. The no-show rate rises from 15.2% for patients with no prior no-shows to 20.3% with one, 26.7% with two and 30.6% with three.
- Patients with three prior no-shows are about twice as likely to miss appointment as patient with none.
- Patients with 4 or more prior no-shows show rates around 50%, but there are only 19 such appointments, so this is not reliable.

### Recommendations:
- Flag patients with one or more prior no-shows as high-risk at the time of booking.
- Send them the strongest reminder (SMS + Whatsapp + Call) and ask for confirmation.
- Offer them morning slots and shorter lead times.


### 10. Members and Repeat Patients:

### Business Insights:
- Apollo members show better attendance than non-members. Members have a no-show rate of 12.7% compared with 16.9% for non-members, about 4.2 percentage points lower.
- Repeat patients have a much lower no-show rate (8.6%) than first-time patients (66.8%).
- First-time patients are only about 12.6% of appointments but account for about 53% of all no-shows (6132 of 11584).

### Recommendations:
- Treat first-time patients as high-risk and send them the strongest reminder (SMS + Whatsapp + Call) with a confirmation step.
- Encourage patients to join Apollo membership, since members attend more.
- Run follow-up and loyalty initiatives to convert first-time patients into repeat patients.


### 11. Age Group, Gender and Chronic Condition:

### Business Insights:
- Age matters the most. Adults (31-45) have the highest no-show rate (18.0%), followed by young adults (19-30) at 17.9% and middle-aged patients (46-60) at 16.8%.
- Children (0-12) have the lowest rate (13.5%), followed by seniors (60+) at 14.0% and teens (13-18) at 14.7%. The gap between the highest and lowest age group is about 4.5 points.
- Gender has almost no effect. Females (16.0%) and males (15.8%) differ by only 0.2 points.
- Chronic condition has a small effect. Rates range from 15.5% (Hypothyroidism) to 16.7% (Asthma), a gap of about 1.2 points.

### Recommendations:
- Focus reminders and confirmation calls on working-age patients (19-45), who have the highest no-show rates.
- Offer flexible or evening slots and easy rescheduling for this group.
- Use child and senior appointment practices (for example, family-driven bookings) as a model.
- Do not target reminders by gender, since the differences is negligible.


### 12. Visit Reasons:
!['Most Common Visit Reasons'](Charts/Patient_Visit_Reason.png)
!['Visit Reason Distribution'](Charts/Visit_Reason_Distibution.png)

### Business Insights:
- Follow-up (11.7%), Routine Chechup (11.5%), Chronic Condition Management (11.2%) and Digestive Problem (11.0%) are the most common visit reasons, together about 45% of appointments.
- Child Health is the least common reason (1.0%).
- Skin Issue (16.8%) and Joint Pain (16.7%) have the highest no-show rates, while Child Health (14.6%) and Follow-up (15.2%) have the lowest.
- The gap between the highest and lowest reason is only about 2 points, so visit reasons is a week driver of no-shows.

### Recommendations:
- Send extra reminders for Skin Issue and Joint Pain visits.
- Plan doctor capacity around Follow-up and Routine Checkup, since they are the most common.


### 13. Patient Age By Specialty:
- ![Age Distribution by Specialty](Charts/Age_Distribution_by_Specialty.png)

### Business Insights:
- Paediatrics patients are mostly children, with a median age of about 10 years and most patients under 15.
- Psychiatry and Gynaecology serve a wide adult range, with a median age of above 43 and the middle 50% of patients roughly between 28 and 58 years.
- Psychiatry and Gynaecology have a very similar age profile, with patients ranging from young children to people in their 80s.

### Recommendations:
- For Paediatrics, send reminders and confirmations to parents or guardian rather than the child.
- For Psychiatry around Gynaecology, use adult-friendly channels such as Whatsapp and calls.
- Plan slots around each group, for example after-school slots Paediatrics and Flexible timings for working-age adults.


### 14. Revenue Lost to No-Shows:

### Business Insights:
- No-show appointments caused an estimated potential revenue loass of about Rs 16.2 million (Rs 1.62 crore).
- Revenue could be estimated for all 11.584 no-show appointments, so the figure covers every no-show.
- This works out to about Rs 1,400 lost per no-show on average.

### Recommendations:
- Use stronger reminders and confirmation to cut no-shows, since even a small reduction recovers a large amount of revenue.
- Offer freed-up slots to waitlisted patients to recover part of the loss.
- Track revenue lost to no-shows every month to measure the impact of reminder initiatives.


### 15. Average Revenue by Specilaty and Appointment Tyoe:
 
### Business Insights:
- Psychiatry has the highest average revenue per appointment (Rs 2,640), followed by Neurology (Rs 2,076), Urology (Rs 1,989) and Cardiology (Rs 1,941).
- General physician (Rs 633) and Paediatrics (RS 950) have the lowest, so the top specialty earns about 4 times the lowest.
- Home visits earns the most per appointment (1,960), about 51% more than in-clinic (Rs 1,300) and about 79% more than video consults (Rs 1,098).
- Psychiatry and home visits also have the highest no-show rated (24.5% and 26.2%), so each missed appointment costs more in these areas.

### Recommendations:
- Prioritise reminders and confirmation for Psychiatry and home visits, since each no-show here costs the most revenue.
- Protect high-revenue specialties such as Psychiatry, Neurology and Urology with waitlists to refill cancelled or missed slots.
- Review pricing and service mix for low-revenue, high-volume areas such as General Physician and Paediatrics.
- Consider promoting home visits where demand allows, as they bring the highest revenue per appointment.


### 16. Revenue by City and Payment Mode Mix
![Revenue by City](Charts/Revenue_by_City.png)
![Payment Mode Mix](Charts/Payment_Mode_Mix.png)

### Business Insights:
- Bengaluru (Rs 9.99 million) and Delhi (Rs 9.96 million) generate the most revenue, followed by Mumbai (Rs 8.99 million). These three cities bring in about 39% of total revenue.
- The top six cities (adding Hyderabad, Chennai and Kolkata) account for about 68% of revenue.
- Bhopal (Rs 1.68 million), Kochi and Coimbatore generate  the least, nearly 6 times lower than Bengaluru.
- Insurance is the largest payment mode (21.1%), the other six modes are almost equal, between 12.9% and 13.3%.
- Cash is the smallest mode (12.9%), so about 87% of payments are cashless.

### Recommendations:
- Priorities reminders and no-show reduction is Bengaluru, Delhi and Mumbai, since each missed appointment there costs the most revenue.
- Study growth opportunities in low-revenue cities such as Bhopal, Kochi and Coimbatore.
- Strengthen insurance tie-ups and claim processing, since insurance is the largest payment mode.
- Keep a wide range of digital payment options, as patients use all modes almost equally.


### 17. Insurance and Out-of-Pocket Payment:

### Business Insights:
- Average out-of-pocket payment is similar across all five insurers, from Rs 844 (Niva Bupa) to Rs 871 (New India Assurance), a gap of only about Rs 27.
- New India Assurance has the highest average out-of-pocket amount (Rs 871) and the highest total revenue (Rs 3.13 million).
- Total revenue is spread almost equally across providers, about Rs 3.0 to 3.1 million each (about Rs 15.25 million) in total.
- Average revenue equals average out-of-pocket for every provider, so the revenue recorded is the amount patients pay themselves.

### Recommendations:
- Keep tie-ups with all five insurers, since each brings in about the same revenue.
- Review co-pay terms with New India Assurance and Star Health, where patients pay slightly more out of pocket.
- Promote insurance options ti improve affordability for patients.


### 18. Doctor Utilisation by Specialty:

### Business Insights:
- Gastroenterology (77.3%), Endocrinology (77.1%) and Cardiology (76.8%) have the highest doctor utilisation.
- Psychiatry (76.2%), Opthalmology (76.2%) and ENT (76.3%) have the lowest.
- The gap between the highest and lowest specialty is only about 1.1 percentage points, so utilisation is almost the same across all specialties at around 76% to 77%.

### Recommendations:
- Since utilisation is already uniform, improve it across the board by cutting no-shows, which leave doctor slots empty.
- Review scheduling for Psychiatry, Opthalmology and ENT, which are slightly below the other.
- Track utilisation by individual doctor and time slot, where bigger differences are more likely to show-up.


### 19. Patient Waiting Time:

### Business Insights: 
- Patients wait about 11 to 12 minutes on average across all specialties and time slots.
- Wait time about varies very little by specialty. Opthalmology (12.0 min), Urology (11.9 min) and Dermatology (11.8 min) are the highest, while Paediatrics (11.2 min), ENT (11.3 min) and Psychiatry (11.3 min) are the lowest, a gap of only about 0.8 minutes.
- Wait time also varies little by time of day. Slots around 10:45 (12.0 min), 12:00 (12.1 min) and 19:45 (12.1 min) are slightly higher, while 14:00 (10.9 min) and 19:15 (10.8 min) are slightly lower, a gap of about 1.3 minutes.
- Overall, waiting time is short and consistent, so it is not a major problem.

### Recommendations:
- Maintain the current scheduling, since waiting time is already low and uniform.
- Look at Opthalmology, Urology and Dermatology for small improvements, as they have the longest waits.
- Monitor late-morning and lunch-hour slots (around 10:45 and 12:00) where waiting is slightly higher.


### 20. Consultation Duration vs Patient Satisfaction:
!['Duration vs Satisfaction'](Charts/Duration_vs_Satisfaction.png)

### Business Insights:
- The scatter plot shows no clear relationship between consultation duration and patient satisfaction.
- Satisfaction scores range widely (from 1 to 5) at every duration, from aboit 5 to 45 minutes/
- Very low scores are rare and occur at all durations, so longer consultations do not guarantee higher satisfaction.

### Recommendations:
- Do not extend consultations only to raise satisfaction, since duration does not change it much.
- Look at other drivers such as waiting time, doctor communication and clinic experience.
- Collect feedback comments to understand the causes of low scores.


### 21. Doctor Experience vs Fee Charged :
!['Doctor Experience vs Fee Charged'](Charts/Doctor_Experience_vs_Fee.png)

### Business Insights:
- Doctor experience and fee charged have a weak positive relationship (correlation 0.146).
- Average fee generally rises with experience level, from about Rs 1,306 at 2 years to about Rs 2,330 at 30 years, but the trend is uneven (for example Rs 1,097 at 9 years).
- Fees vary widely at every experience level, so experience explains only a small part of the fee charged.
- Some appoinments have a fee of Rs 0 at every experience level.

### Recommendations:
- Use experience as one factor in fee setting, along with specialty and appointment type, which matter more.
- Review the Rs 0 fee appointments to confirm whether they are free consultations or missing data.
- Position senior doctors for premium or complex consultations, where higher fees are already seen.
 
 






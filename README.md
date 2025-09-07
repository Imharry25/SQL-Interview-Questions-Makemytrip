# SQL-Interview-Questions-Makemytrip
-- Booking Table
CREATE TABLE booking_table (
    booking_id VARCHAR(10),
    booking_date DATE,
    user_id VARCHAR(10),
    line_of_business VARCHAR(20)
);

INSERT INTO booking_table (booking_id, booking_date, user_id, line_of_business) VALUES
('b1',  '2022-03-23', 'u1', 'Flight'),
('b2',  '2022-03-27', 'u2', 'Flight'),
('b3',  '2022-03-28', 'u1', 'Hotel'),
('b4',  '2022-03-31', 'u4', 'Flight'),
('b5',  '2022-04-02', 'u1', 'Hotel'),
('b6',  '2022-04-02', 'u2', 'Flight'),
('b7',  '2022-04-06', 'u5', 'Flight'),
('b8',  '2022-04-06', 'u6', 'Hotel'),
('b9',  '2022-04-06', 'u2', 'Flight'),
('b10', '2022-04-10', 'u1', 'Flight'),
('b11', '2022-04-12', 'u4', 'Flight'),
('b12', '2022-04-16', 'u1', 'Flight'),
('b13', '2022-04-19', 'u2', 'Flight'),
('b14', '2022-04-20', 'u5', 'Hotel'),
('b15', '2022-04-22', 'u6', 'Flight'),
('b16', '2022-04-26', 'u4', 'Hotel'),
('b17', '2022-04-28', 'u2', 'Hotel'),
('b18', '2022-04-30', 'u1', 'Hotel'),
('b19', '2022-05-04', 'u4', 'Hotel'),
('b20', '2022-05-06', 'u1', 'Flight');

-- User Table
CREATE TABLE user_table (
    user_id VARCHAR(10),
    segment VARCHAR(10)
);

INSERT INTO user_table (user_id, segment) VALUES
('u1', 's1'),
('u2', 's1'),
('u3', 's1'),
('u4', 's2'),
('u5', 's2'),
('u6', 's3'),
('u7', 's3'),
('u8', 's3'),
('u9', 's3'),
('u10', 's3');

# **📝 Questions & Solutions**
## 1️⃣ Show, for each segment, the total number of users and the number of users who booked a flight in April 2022
<img width="764" height="266" alt="image" src="https://github.com/user-attachments/assets/39c0ef8b-c86e-421a-98c1-cc19713cd685" />



## 2️⃣ Identify users whose first booking was a hotel booking
<img width="735" height="192" alt="image" src="https://github.com/user-attachments/assets/256c7bd7-b85f-47be-9ad2-52438e8d271e" />


## 3️⃣ Calculate the number of days between the first and last booking of user u1
<img width="796" height="130" alt="image" src="https://github.com/user-attachments/assets/a4efd43b-a81d-49df-88f4-fa3909124a91" />


## 4️⃣ Count the number of flight and hotel bookings in each user segment for 2022
<img width="887" height="280" alt="image" src="https://github.com/user-attachments/assets/39612f62-c022-4434-a374-ff2d6b350056" />


## 5️⃣ For each segment, find the user who made the earliest booking in April 2022, and also return how many total bookings that user made in April 2022.

<img width="897" height="312" alt="image" src="https://github.com/user-attachments/assets/053e8015-17e8-4a0e-bcd0-61912778a93a" />


📌 These queries were asked in a MakeMyTrip SQL interview and cover important topics like:

Window functions

Aggregations with CASE

Joins

Date functions

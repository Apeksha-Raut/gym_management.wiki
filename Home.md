Welcome to the gym_management wiki!

# Gym Management App for Frappe

A simple Gym Management system built on **Frappe Framework** to manage gym members, trainers, memberships, payments, and attendance logs.

## Features

- **Member Management**
  - Add and manage gym members
  - Membership type assignment
  - Track joining and expiry dates
  - Age calculation from date of birth
  - Assign trainers to members

- **Trainer Management**
  - Add trainers and their specialization
  - Assign trainers to members

- **Membership Management**
  - Add different membership plans with duration and price
  - Automatically calculate membership expiry dates

- **Payments**
  - Record payments from members
  - Track payment method and amount

- **Attendance Logs**
  - Track member check-in and check-out
  - Prevent future check-ins/check-outs
  - Session duration calculation
  - Prevent multiple check-ins per day

- **Reports**
  - Member attendance report with session duration
  - Filter by date and member

---

## Installation

1. Navigate to your Frappe bench apps folder:

```bash
cd frappe-bench/
git clone git@github.com:Apeksha-Raut/gym_management.git
bench get-app gym_management
bench --site your-site install-app gym_management


# Payroll

Base URL: `https://api.bexio.com`

Employee management, absences (vacation, sick leave), and payslip PDF retrieval.

## Employees

### Retrieves all active employees
`GET /4.0/payroll/employees`
### Create employee
`POST /4.0/payroll/employees`
Nationality should be in ISO Alpha-2 format. Special values: '11' = unknown, '22' = stateless.
Fields: `email`, `first_name`, `last_name`, `personal_number`, `nationality`, `iban`, `ahv_number`, `marital_status`, `gender`, `date_of_birth`, `address`, `language`, `phone_number`, `annual_vacation_days`
### Retrieve a single employee on a specific date
`GET /4.0/payroll/employees/{employeeId}`
Fields: `employeeId`, `date`
### Update employee
`PATCH /4.0/payroll/employees/{employeeId}`
Fields: `employeeId`, `email`, `first_name`, `last_name`, `personal_number`, `nationality`, `iban`, `ahv_number`, `marital_status`, `gender`, `date_of_birth`, `address`, `language`, `phone_number`, `annual_vacation_days`

## Absences

### Retrieving absences of employee for given year
`GET /4.0/payroll/employees/{employeeId}/absences`
Fields: `employeeId`, `businessYear`
### Create absence for employee
`POST /4.0/payroll/employees/{employeeId}/absences`
Fields: `employeeId`, `reason`, `start_date`, `end_date`, `half_day`, `continued_pay`, `disability`, `paid_hours`
### Retrieving absence for employee with given absence id
`GET /4.0/payroll/employees/{employeeId}/absences/{absenceId}`
Fields: `employeeId`, `absenceId`
### Updating existing absence
`PUT /4.0/payroll/employees/{employeeId}/absences/{absenceId}`
Fields: `employeeId`, `absenceId`, `reason`, `start_date`, `end_date`, `half_day`, `continued_pay`, `disability`, `paid_hours`
### Deleting employee absence with given id
`DELETE /4.0/payroll/employees/{employeeId}/absences/{absenceId}`
Fields: `employeeId`, `absenceId`

## Documents

### Retrieving pdf for employee for given month
`GET /4.0/payroll/employees/{employeeId}/paystub-pdf/{year}/{month}`
Fields: `employeeId`, `year`, `month`

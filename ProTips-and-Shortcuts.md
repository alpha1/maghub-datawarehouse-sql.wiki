## Use variables to store dates and save time manually updating monthly reports

```
//gets issues in the month by only setting the month's start date  
SET @start_date = "2018-12-01";  
SET @end_date = LAST_DAY(@start_date);    
SELECT * FROM dim_issue WHERE dim_issue.report_date BETWEEN @start_date AND @end_date  
```

## Use functions to get current month
```
//returns the issues with a report date in the current month  
SET @start_date = DATE_ADD(DATE_ADD(LAST_DAY(CURDATE()), INTERVAL 1 DAY),INTERVAL - 1 MONTH) AS first_day;  
SET @end_date = LAST_DAY(CURDATE());  
SELECT * FROM dim_issue WHERE dim_issue.report_date BETWEEN @start_date AND @end_date  
```

## Use functions to get next month
```
//get next month's issues by report date  
SET @start_date = DATE_FORMAT(CURDATE() + INTERVAL 1 MONTH,'%Y-%m-01');
SET @end_date = LAST_DAY(CURDATE() + INTERVAL 1 MONTH);
SELECT * FROM dim_issue WHERE dim_issue.report_date BETWEEN @start_date AND @end_date
```

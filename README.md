# fawts
Forming a Weekly Time Series

TSQL
SELECT TOP (100) PERCENT format(ArrivalDateYear, '####') + format(ArrivalDateWeekNumber, '0#') AS [Date (Year and Week No)], COUNT(IsCanceled) AS IsCancelled
FROM     dbo.H1
WHERE  (IsCanceled = 1)
GROUP BY ArrivalDateYear, ArrivalDateWeekNumber
ORDER BY ArrivalDateYear, ArrivalDateWeekNumber

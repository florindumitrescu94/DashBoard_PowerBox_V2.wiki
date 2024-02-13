
 ## No power consumption recording between GET_POWER() cycles. 

Oversight on my part. The power consumption is recorded and added every time the GET_POWER() function runs. However, there might be a bit of downtime between function runs when the power consumption does not get recorded. 

- SOLVED. Please see and upload new Arduino code

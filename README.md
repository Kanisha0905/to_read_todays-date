# to_read_todays-date
import datetime
td=0
now=datetime.datetime.now()
print(now.day)
if now.month==2:
    td=28
elif now.month in(1,3,5,7,810,12):
    td=31

else:
    td=30
print("total remaining days in the current month are:",td-now.day)

OUTPUT
4
total remaining days in the current month are: 27

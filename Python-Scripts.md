# Simple Script to find Time differences:
# ---------------------------------------

import datetime as dt  
start_time="00:42:38.751"  
end_time="00:42:45.016"  
start_t = dt.datetime.strptime(start_time,'%H:%M:%S.%f')  
end_t = dt.datetime.strptime(end_time,'%H:%M:%S.%f')  
diffrcs = (end_t - start_t)  
  
print diffrcs  
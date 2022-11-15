# Dear fellow plane trackers

## The plane tracker is meant to be build as simple as possible and be very accessible. The following steps are necessary to make it work.

1) Buy RAPID API. This is about $10.00 a month for about 10.000 requests; https://rapidapi.com/adsbx/api/adsbexchange-com1/. Fill in these API keys in Class.py

2) Get twitter developer and get your API keys. Fill in these API keys under the correct variables and run some tests. Do this before Elon Musk shuts all bots down.

3) Fill in the correct CALLSIGN and ICAO code. The Call sign and corresponding ICAO code can easily be found by going to http://flightradar24.com. 

4) I used Google cloud - Ubuntu environment to host this script. It is very lightweight and you get $300.00 free credit in the first couple months.

5) To let the script run in the background on google cloud I use the following command: nohup python3 -u Main.py &>> activity.log& . This will start the program and run it till either the condition is False or till it is stopped by an external factor.

6) To stop the script the following technique I found to work best. This kills the Nohup branch: 
pstree -p
 ├─python3(2233)───{python3}(2312)
kill -9 2233


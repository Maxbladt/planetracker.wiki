# Dear plane spotters,

This plane bot uses the RAPID API of ADSB to send a tweet out whenever a plane with a certain callsign takes off or lands. Next to this it shows the flight and distance of the plane when it has landed. 

Every time the bot is run it creates two files: A log file and a CSV file. The aim of the log file is to log every event in the program and show any exceptions or errors which can be used for debugging. The plane CSV file stores where the plane has landed, at what time and what the time was the plane took to go from one place to another and the distance. 

From the CSV handlers the only thing you need is the:[small_medium_big_airports.csv(https://github.com/Maxbladt/planetracker/blob/main/CSV_handlers/small_medium_big_airports.csv). The rest of the programs are used to change from all airports to the airports of interest.

To start this bot on your own the only two things you need are a Twitter development account and the rapid API of ADSB ($10.00 per month).

Good luck!

Max
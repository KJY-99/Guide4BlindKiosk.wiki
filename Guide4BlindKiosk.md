**# Project (Guide4BlindKiosk)**
The project's purpose is to ensure that the user who is visually blind is capable getting details of the bus arrival.

## Plans to create a tribute program for this project. Just a thought/planning process.

1. User is alerted by sound to put on the earbud/device to listen to instructions as to use of the program/kiosk.
2. User is prompted to tell the program/kiosk of the bus number he/she is interested in.
3. Through the use of Whisper's OpenAI convert the voice of any person's language/dialect to determine the bus number that the person is interested in.
4. Pull data from LTA's datamall API pertaining bus numbers and their arrival timing.
5. Using a free vocal synthesizer(Voicevox) to reply the user on the bus details such as bus arrival/bus has arrived/estimated time of arrival.


5a. Should the bus have not reached the destination, put on vocal the estimated time of arrival and remind the user to keep the earbud/device on for further prompting of time such that the user would know.
5b. Should the bus have arrived, put the vocal on repeat that the bus number has currently arrived.
5c. Should the bus leave, reset the program.


Problems regarding this program:
1) Voicevox can only do text to speech of the japanese language (unable to tell the user details in english/other dialects)(only free software that was found)

2) vocal reminders cannot be of different language/dialect. 
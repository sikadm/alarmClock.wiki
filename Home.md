Welcome to the alarmClock wiki!

In this repository, there is code for a very similar alarm clock.

I considered adding an LCD screen or 7 segment displays but in the interest of cost efficiency, opted against it. If a person wanted to check the time, they would just have to look at their screen (either the computer time or the Serial Monitor), or their phone, or watch or something else. Sorry, business is business.

What I did require for this was a real time clock, a piezo buzzer, and a few push buttons (3 to be exact) and a battery (or really any power source). The real time clock allows the time to be kept without having to worry about interrupts and delays. The (somewhat excessive) number of pushbuttons also simplify the alarm setup for the user. There is a button to set the hour, one for the minutes, and one that allows you to alternate between setting the alarm and displaying the time. 

The first thing the user must do is set the time. Then, after hitting the set button, the time is stored and the alarm time can be set. Hitting the set button once more will store the alarm. Once the alarm goes off, the user can hit set again to turn it off, which will also prompt another alarm to be set.

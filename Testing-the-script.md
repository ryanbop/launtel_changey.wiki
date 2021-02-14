# Preamble
If you are at this step you should have already completed the following:<br>
1. Getting your information<br>
2. Modify One of the two scripts<br>
<br>
[If you have not done that by this point please return to the main wiki page.](https://github.com/ryanbop/launtel_changey/wiki)
# The Test
This is a simple test to see if you get past the logon screen. Simple instructions below:<br>
1. Open the script in ISE or VSCode or your preferred Code Editor (that supports running a PowerShell terminal)<br>
2. Select the first 11~ lines (this should be from the top of the script to the first `Invoke-WebRequest<br>
3. Press "F8", the output will look similar to the picture below:<br>
<insert picture here, of the bottom line of code showing the output length>
3a. "RawContentLength" should be between 90,000 and 100,000. If it is approx 13227 in length this means that you have not successfully authenticated. 
## The secondary test
Now that you have done a brief test to ensure that you can actually log in, lets just go all in and do the full thing. With the script open simply press "F5" to run the full script, if both output's are over 90,000 in length then you should be good and the portal should update to show "change in progress".

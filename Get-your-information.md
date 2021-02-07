# Variables to end with
Most importantly your Launtel Username and Password.<br>
$username = "youremail@example.com"<br>
$password = "yourtotallysecurepassword" #Note: this is currently stored in plain text, there is a plan to change this. 

$service_id = "12345"<br>
$avc_id = "AVC123456789012"<br>
$location_id = "LOC123456789012"<br>
$psid = "824" <br>

## Service ID
This should be a 5 digit number.<br>
$service_id = "12345"

## AVC ID
AVC or Active Virtual Circuit. Info from Launtel: The AVC is an individual connection ID that stands for active virtual circuit. You are sort of correct in saying it "links" to your NBN gear, it is used in concert with the LOCID (Location ID) to provide a service with a unique ID on a port at a location. 
This should be a 12 digit number with AVC in front of it.<br>
$avc_id = "AVC123456789012"

## Location ID
Your location ID is linked to your physical property. <br>

This should be a 12 digit number with LOC in front of it. <br>
$location_id = "LOC123456789012"<br>
## PSID
This is the variable that actually changes your NBN speed, in this example we are using "824" which is HFC NBN50.<br>
$psid = "824"

### PSID's or what we have so far
<h4>FTTP</h4>
<li>1000/400 = 803</li>
<li>1000/50 = 800</li>
<li>500/200 = 1051</li>
<li>250/100 = 777</li>
<li>100/40 = 774</li>
<li>nbn50 = 776</li>
<li>nbn25 = 775</li>
<h4>HFC</h4>
<li>1000/50 = 833</li>
<li>400/50 = 837</li>
<li>250/25 = 831</li>
<li>100/40 = 822</li>
<li>100/20 = 829</li>
<li>nbn50 = 824</li>
<li>nbn25 = 823</li>
<h4>Fixed Wireless</h4>
<li>FW25/5 = 812</li>
<li>FW+75/10 = 821</li>
<h4>FTTC</h4>
<li>100/40 = 820</li>
<li>100/20 = 828</li>
<li>nbn50 = 819</li>
<li>nbn25 = 818</li>
<h4>FTTB</h4>
<li>100/40 = 817</li>
<li>100/20 = 827</li>
<li>nbn50 = 816</li>
<li>nbn25 = 814</li>
<h4>FTTN</h4>
<li>100/40 = </li>
<li>100/20 = </li>
<li>nbn50 = </li>
<li>nbn25 = </li>

## Launtel Provided Information
[More Info (thanks to "Agent-Squirrel")](https://kb.launtel.net.au/en/software/launtel_nbn/nbn_glossary)

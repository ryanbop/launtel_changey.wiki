# Overview
In this short guide we will setup (this) script, for use over two different days. Doing the script this way allows you to have finer control over when the change will happen. <br>
This will require you to have completed the "[Getting your information](https://github.com/ryanbop/launtel_changey/wiki/Get-your-information)" section. 
# What needs to be changed
## Variables
You will need to change out the following variables, [more information here](https://github.com/ryanbop/launtel_changey/wiki/Get-your-information). These variables will be at the top of the script (lines 4-10)<br>
`$username = "youremail@example.com"`<br>
`$password = "yourtotallysecurepassword"`<br>

`$service_id = "12345"`<br>
`$avc_id = "AVC123456789012"`<br>
`$location_id = "LOC123456789012"`<br>

### psid
The psid needs to change based on the day. In the default version of the script these days are Friday and Sunday.<br>

You will want to change the PSID on Friday to be the faster preset for weekend use, and the Sunday PSID will need to be set to the lower speed for weekday use.

In this example we will use HFC 100/40 for Friday morning and HFC 25/5 for Sunday night.<br>
`#Friday PSID $psid = "822"`<br>
`#Sunday PSID $psid = "823"`

#Final Script
## Friday Script
<Script Start>
<br>
Script made by ryanbop<br>
<br>
$service_id = "12345"<br>
$avc_id = "AVC123456789012"<br>
$location_id = "LOC123456789012"<br>
<br>
Launtel Creds<br>
$username = "youremail@example.com"<br>
$password = "yourtotallysecurepassword" #something something insert ConvertTo-SecureString<br>
$psid = "822"<br>

$params = @{id="login-form";username=$username;password=$password}<br>
Invoke-WebRequest -Uri "https://residential.launtel.net.au/login" -Method Post -Body $params -SessionVariable $launtel<br>
Write-Host "Connected"<br>
$change_params = @{id="";psid="$($psid)";locid="$($location_id)";avcid="$($avc_id)";unpause=0;'btn-confirm-back-new-service'="confirm"}<br>
Invoke-WebRequest -Uri "https://residential.launtel.net.au/confirm_service?psid=$($psid)&unpause=0&service_id=$($service_id)&upgrade_options=&avcid=$($avc_id)&locid=$($location_id)" -WebSession $launtel -Method POST -Body $change_params<br>
Write-Host "WebRequest Sent, check "<br>

*** (GitHub formatting appears to have broken???)
## Sunday Script
<Script Start>
<br>
Script made by ryanbop<br>
<br>
$service_id = "12345"<br>
$avc_id = "AVC123456789012"<br>
$location_id = "LOC123456789012"<br>
<br>
Launtel Creds<br>
$username = "youremail@example.com"<br>
$password = "yourtotallysecurepassword" #something something insert ConvertTo-SecureString<br>
$psid = "822"<br>

$params = @{id="login-form";username=$username;password=$password}<br>
Invoke-WebRequest -Uri "https://residential.launtel.net.au/login" -Method Post -Body $params -SessionVariable $launtel<br>
Write-Host "Connected"<br>
$change_params = @{id="";psid="$($psid)";locid="$($location_id)";avcid="$($avc_id)";unpause=0;'btn-confirm-back-new-service'="confirm"}<br>
Invoke-WebRequest -Uri "https://residential.launtel.net.au/confirm_service?psid=$($psid)&unpause=0&service_id=$($service_id)&upgrade_options=&avcid=$($avc_id)&locid=$($location_id)" -WebSession $launtel -Method POST -Body $change_params<br>
Write-Host "WebRequest Sent, check "<br>
<Script End>
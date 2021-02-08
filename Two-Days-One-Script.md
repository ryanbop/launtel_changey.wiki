In this brief article you will be shown how to setup the script. This will require you to have completed the "[Getting your information](https://github.com/ryanbop/launtel_changey/wiki/Get-your-information)" section. 
# Downloading the scripts
[Download this script](https://github.com/ryanbop/launtel_changey/blob/main/Launtel_DateChanger_GIT.ps1), once download open it in your favorite text editor. 
# What needs to be changed
## Variables
You will need to change out the following variables, [more information here](https://github.com/ryanbop/launtel_changey/wiki/Get-your-information). These variables will be at the top of the script (lines 2-9), the PSID will be in the next section.<br>
`$username = "youremail@example.com"`<br>
`$password = "yourtotallysecurepassword"`<br>

`$service_id = "12345"`<br>
`$avc_id = "AVC123456789012"`<br>
`$location_id = "LOC123456789012"`<br>

## psid
The psid needs to change based on the day. In the default version of the script these days are Friday and Sunday.<br>

You will want to change the PSID on Friday to be the faster preset for weekend use, and the Sunday PSID will need to be set to the lower speed for weekday use.

In this example we will use HFC 250/25 for Friday and HFC 50/20 for Sunday.<br>
`#Friday PSID $psid = "831"`<br>
`#Sunday PSID $psid = "824"`

# Final example script
<Script Start>
<br>
Script made by ryanbop<br>
<br>
$service_id = "12345"<br>
$avc_id = "AVC123456789012"<br>
$location_id = "LOC123456789012"<br>
<br>
#Launtel Creds<br>
$username = "youremail@example.com"<br>
$password = "yourtotallysecurepassword" #something something insert ConvertTo-SecureString<br>
<br>
#Changes Speed if Friday<br>
if(((Get-Date).DayOfWeek) -eq 'Friday') {<br>
    $psid = "831" <#Change Me#><br>
<br>
    $params = @{id="login-form";username=$username;password=$password}<br>
    Invoke-WebRequest -Uri "https://residential.launtel.net.au/login" -Method Post -Body $params -WebSession $launtel<br>
    Write-Host "Connected"<br>
    $change_params = @{psid="$($psid)";locid="$($location_id)";avcid="$($avc_id)";unpause=0;'btn-confirm-back-new-service'="confirm"}<br>
    Invoke-WebRequest -Uri "https://residential.launtel.net.au/confirm_service?psid=$($psid)&unpause=0&service_id=$($service_id)&upgrade_options=&avcid=$($avc_id)&locid=$($location_id)" -WebSession $launtel -Method POST -Body $change_params <br>
    Write-Host "WebRequest Sent, check "<br>
}<br>
#Changes Speed if Monday<br>
elseif (((Get-Date).DayOfWeek) -eq 'Sunday') {<br>
    $psid = "824" <#Change Me#><br>
<br>
    $params = @{id="login-form";username=$username;password=$password}<br>
    Invoke-WebRequest -Uri "https://residential.launtel.net.au/login" -Method Post -Body $params -WebSession $launtel<br>
    Write-Host "Connected"<br>
    $change_params = @{psid="$($psid)";locid="$($location_id)";avcid="$($avc_id)";unpause=0;'btn-confirm-back-new-service'="confirm"}
    Invoke-WebRequest -Uri "https://residential.launtel.net.au/confirm_service?psid=$($psid)&unpause=0&service_id=$($service_id)&upgrade_options=&avcid=$($avc_id)&locid=$($location_id)" -WebSession $launtel -Method POST -Body $change_params <br>
    Write-Host "WebRequest Sent, check "<br>
}<br>
<br>
<Script End>
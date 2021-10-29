# storyline: Send an email

# Variable can have an underscore or any alphanumeric value

# Body of email
$msg = "hello there"

# echoing to the screen.
write-host -BackgroundColor Red -ForegroundColor White $msg

# Email From Address
$email = "caleb.desruisseaux@mymail.champlain.edu"

# to address
$toemail = "deployer@csi-web"

# sending email
Send-MailMessage -From $email -To $toemail -Subject "A Greeting" -Body $msg -SmtpServer 192.168.4.22
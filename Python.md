https://python.land/python-tutorial

# Create venv (in project dir)

python3 -m venv .venv

# venv activeren

source .venv/bin/activate

# venv deactiveren

deactivate

# Install module with pip

python3 -m pip install <module name>

Test smtp settings with Python:

import smtplib



mailserver = smtplib.SMTP('smtp.office365.com',587)

mailserver.ehlo()

mailserver.starttls()

username = "<USERNAME>"

password = "<PASSWORD>"

sender = "<SENDER@DOMAIN.SUFFIX>"

recipient = "<RECIPIENT@DOMAIN.SUFFIX>"

mailserver.login(username, password)

#Adding a newline before the body text fixes the missing message body

mailserver.sendmail(sender,recipient,'\npython email')

mailserver.quit()
# LoanGuard
APK INSTALL AND ZIPFILE AND UNZIP IT
APK = the parcel that carries an app to your phone.
When you install an app on your Android phone, you open a parcel (an APK). Inside is the app plus a list saying what the app wants to do on your phone.

Permissions = the list on the parcel.
For example:

"I want to see your contacts"
"I want to read your SMS"
"I want to use your camera"

Why this matters for you
A bad loan app is like a parcel that looks like a gift but secretly steals from you. Its list says, "I want your contacts, SMS and photos," even though a loan app doesn't need them.

A cybersecurity analyst is the person who opens suspicious parcels safely and checks the list. If the list looks dangerous, they warn people.

Your project, LoanGuard, does exactly this. You give it a parcel (APK), and it reads the list and says "Danger: this app wants your contacts and SMS."

So today's task is simple:

Download one safe parcel (an APK from F-Droid).
Open it like a zip file.
Look at the list inside.

You aren't installing or running anything. You're only looking inside, like opening a box.

Does that make sense? If you like, I can explain just one part more, such as "permissions" or "why unzip
An APK is a zip file, and I opened one safely.
AndroidManifest.xml lists the permissions.
classes.dex holds the code, and META-INF holds the developer's signature.

COMMANDS
cd ~/Downloads	Go into your Downloads folder
ls *.apk	:List only the APK files in that folder
mkdir apk_out:	Make a new empty folder called apk_out
unzip F-Droid.apk -d apk_out:Open the APK and put its files into apk_out
ls apk_out:List what's inside the apk_out folder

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



python installation work
The big picture

You want to become a cybersecurity analyst. For your major project, you're building a tool called LoanGuard. You give it a suspicious Android app file (APK), and it tells you whether the app is dangerous.

What is Terminal?
Terminal is a black window on your Mac where you give instructions by typing, instead of clicking. It's like texting your computer. We use it because that's how developers and analysts work.

What is Python?
Python is a programming language, the language we use to write LoanGuard. Just as you speak Kannada or English to a person, you write Python to tell a computer what to do.

What is Androguard?
It's a ready-made tool, made by other people, that can read inside an APK. We use it so we don't have to write that part from scratch.

What is the script?
A script is a small Python program, a file with instructions. Ours says: "Open this APK, and print its name and permissions." That's the first small piece of LoanGuard.

Where do you write it?
You don't write it in any app. You paste it into Terminal, and Terminal creates the file for you. That's the only place.

What you're doing today, in one line
You're teaching your Mac to read an app's permission list automatically, which is exactly what a security analyst does.

Don't worry about the rest right now. If today feels too heavy, you can stop after getting Python installed. Learning the TryHackMe rooms is already good progress.

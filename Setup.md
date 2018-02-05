# Main Setup
This might take a while, but should be straightforward and simple.

Make sure you followed the requirements install page first!

### Step 1:
Clone the Git repository `git clone https://github.com/Electromaster232/PyPomf.git`

This will clone everything into a nice `PyPomf` directory

### Step 2:
This requires a SQLite Database (MongoDB Coming Soon I promise ;o)
I have provided a nice script to set this up for you.
Assuming you have not already, `cd`/ go into the PyPomf directory. (if your on Windows open CMD and get to the directory)

Type `python3 sqlitebuilder.py`. This will create a keys.db file.

### Step 3:
Now we need to actually create our configuration file. The `config.py` is in the gitignore, so you will have to create it yourself, place it in the root of PyPomf.

Open the file and Copy+Paste the following:
```
class Config:
    OWNER = ""
    UPLOAD_FOLDER = ''
    ALLOWED_EXTENSIONS = (['txt', 'pdf', 'png', 'jpg', 'jpeg', 'gif'])
    DATABASE = ''
    OWNERKEY = ''
```

Fill in the `Owner` field with either an email address or some other form of contacting you (such as your Discord name and discrim).

Get the **FULL** path to the Files directory and put it in the `UPLOAD_FOLDER` quotes.

Also get the path to the keys.db file, and do the same as above.

Now we must generate a secret Owner-only key. This key will allow you to add new users keys to the site.

Save the config file for now.

### Step 4:
Creating the owner only key.
From the root of the PyPomf folder, once again in cmd if your on Windows, type `python3 keygen.py`. This will launch my auto key generator. Follow the prompts in there to continue, and MAKE SURE to copy the key once it is generated. Save it somewhere safe.

### Step 5:
Adding the Owner key to the config file.
Once again open the config.py file, and paste your key in the OWNERKEY space.

### Step 6:
Step 6 is actually putting the system into production, to do that I will link you to Flask's documentation.
[Flask Deployment Docs](http://flask.pocoo.org/docs/0.12/deploying/#deployment)

Because this is getting very long, I will continue in the setup-continued page.
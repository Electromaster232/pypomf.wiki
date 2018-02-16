### Step 1:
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

### Step 2:
Creating the owner only key.
From the root of the PyPomf folder, once again in cmd if your on Windows, type `python3 keygen.py`. This will launch my auto key generator. Follow the prompts in there to continue, and MAKE SURE to copy the key once it is generated. Save it somewhere safe.

### Step 3:
Adding the Owner key to the config file.
Once again open the config.py file, and paste your key in the OWNERKEY space.

That's it! Now we just need to get deployed onto a web server. This step is kinda tricky, so it'll be on its own page
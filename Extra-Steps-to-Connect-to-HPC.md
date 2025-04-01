# 🚀 Expanse HPC Jupyter Notebook Workshop Guide 🚀

## 👋 Welcome to Your Supercomputing Journey! 👋

if you're not a student or teacher at [CSUSB](https://csusb-hpc.nrp-nautilus.io/) , ask a teacher from your school to create an allocation for you on [SDSC's Expanse HPC](https://allocations.access-ci.org/resources/expanse.sdsc.access-ci.org) using the [ACCESS CI program](https://access-ci.org/get-started/for-educators/), which provides free access to computing tools like Jupyter for classroom use. 

This fun guide will help you access powerful Jupyter Notebooks on SDSC's Expanse supercomputer. Let's get computing! ✨

## 🔑 Step 1: Portal Login 🔑

1. 🌐 Open your browser and go to: [https://portal.expanse.sdsc.edu/](https://portal.expanse.sdsc.edu)
2. 🔐 Log in with your credentials
   - You'll see the Expanse Portal with the red SDSC logo and navigation menu
   - You should be logged in as your username (shown in top right corner)

## 💻 Step 2: Launch Shell Access 💻

1. 👀 Find and click on the **"expanse Shell Access"** app
   - Look in the Pinned Apps section with the terminal ">" icon
   - It's in the first row of apps, on the right side

## 🛠️ Step 3: Set Up Your Environment 🛠️

1. 🧩 Add Galyleo to your PATH:
   ```bash
   export PATH="/cm/shared/apps/sdsc/galyleo:${PATH}"
   ```

2. 🔍 Check your account information:
   ```bash
   expanse-client user -r expanse
   ```

3. 📋 You'll see a table like this:
   ```
   ╭───┬───────┬───────┬─────────┬──────────────┬──────┬───────────┬─────────────────╮
   │   │ NAME  │ STATE │ PROJECT │  TG PROJECT  │ USED │ AVAILABLE │ USED BY PROJECT │
   ├───┼───────┼───────┼─────────┼──────────────┼──────┼───────────┼─────────────────┤
   │ 1 │ XXXX  │ allow │ YYYY    │ TG-ABC123456 │  10  │    3000   │        25       │
   ╰───┴───────┴───────┴─────────┴──────────────┴──────┴───────────┴─────────────────╯
   ```

4. ✏️ Note your PROJECT value (e.g., "YYYY" in this example)

## 🚀 Step 4: Launch Your Notebook 🚀

1. 🔥 Launch Jupyter with your project information:
   ```bash
   galyleo launch --account YYYY --partition shared --cpus 2 --memory 4 --time-limit 00:30:00 --env-modules cpu/0.17.3b,anaconda3/2021.05
   ```

   - ⚠️ Replace `YYYY` with YOUR project ID!
   - This config gives you:
     - 🧠 2 CPU cores
     - 💾 4GB of memory
     - ⏱️ 30 minutes of compute time
     - 📦 CPU and Anaconda modules

2. ⏳ Wait for the system to process (be patient!)

## 🌐 Step 5: Connect to Jupyter 🌐

1. 🎉 When successful, you'll see a message: "Success! Token linked to jobid."

2. 📝 Look for the HTTPS URL that looks like:
   ```
   https://mountain-sunrise-butterfly.expanse-user-content.sdsc.edu/?token=XXXXXXXXXXXXXXXXXXXXXX
   ```

3. 🖱️ Copy the ENTIRE URL (this is your secure access key!)

4. 🔗 Paste it into a new browser tab

5. 🎊 Voilà! Your Jupyter Notebook interface will load when resources are ready

## ⚠️ Important Tips ⚠️

- 🔒 Never share your URL/token - it's your private key!
- ⏰ Your session will end after the time limit (30 min in our example)
- 💾 Files save to your home directory by default
- 🛑 To end early: use "File" → "Shut Down" or cancel the job in terminal

## 🆘 Troubleshooting 🆘

If something goes wrong:
- 🧾 Check your account allocation (is it active?)
- 🔢 Verify you used the correct project ID
- 🔄 Try a different partition if resources are unavailable
- 📞 Still stuck? Contact SDSC support!

## 🎓 Happy Computing! 🎓

Remember, with great computing power comes great responsibility. Use your HPC time wisely! 🧙‍♂️
# Hi there, I'm Dinu Sreekumar 👋

I'm a passionate **student** who loves exploring new horizons in tech. Whether it's building web apps or diving deep into Python projects, I'm always eager to learn and create!

## 🚀 About Me
- 📚 **Student** constantly curious about technology
- 💻 **Skills:** Python | Web Development
- 🌱 Currently learning new things in tech every day
- 🔥 Interested in innovative projects and problem-solving

## 🏆 Featured Project
[![Portfolio](https://img.shields.io/badge/My%20Favorite%20Repo-Virtual%20Piano-blue)](https://github.com/Dinu-Sreekumar/Virtual-Piano)

## 📂 Top Repositories
- [Virtual-Piano](https://github.com/Dinu-Sreekumar/Virtual-Piano)  
- [Zephyrus7.0-Coding](https://github.com/Dinu-Sreekumar/Zephyrus7.0-Coding)  
- [Customer-Churn-Prediction](https://github.com/Dinu-Sreekumar/Customer-Churn-Prediction)  
- [Python-Finance-Tracker](https://github.com/Dinu-Sreekumar/Python-Finance-Tracker)  

## 🌐 Connect with Me
- 🌍 [Website](https://dinu-sreekumar.vercel.app/)
- 💼 [LinkedIn](https://www.linkedin.com/in/dinu-sreekumar)

---

> “Always learning, always growing.”

![Dinu Sreekumar's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Dinu-Sreekumar&show_icons=true&hide_title=true)

# 1. Bind the live system's hardware detection to your hard drive
sudo mount --bind /dev /media/mint/9359581d-3c69-48cf-a4b7-5039d8/dev
sudo mount --bind /proc /media/mint/9359581d-3c69-48cf-a4b7-5039d8/proc
sudo mount --bind /sys /media/mint/9359581d-3c69-48cf-a4b7-5039d8/sys

# 2. Step inside your actual 1TB HDD environment
sudo chroot /media/mint/9359581d-3c69-48cf-a4b7-5039d8

# 3. Force-install the bootloader locally onto the drive (Notice the paths are simple now!)
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --removable /dev/sda

# 4. Exit the hard drive environment safely when finished
exit

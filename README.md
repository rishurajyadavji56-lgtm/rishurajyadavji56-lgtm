<!-- Header Banner -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:1e293b,100:00f5d4&height=190&section=header&text=RISHUREVER&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Code%20Developer&descAlignY=60&descSize=22" width="100%"/>
</div>

<!-- Typing Intro -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00F5D4&center=true&vCenter=true&width=520&lines=IM+CODE+DEVELOPER;ALWAYS+ONLINE+IN+TG+%7C+@woxtar;ALL+TYPE+OF+CODE+AVAILABLE;MY+FAMOUS+APP+IS+MY+OWN+YOUTUBE" alt="Typing SVG" />
</p>

<!-- Quick Badges -->
<div align="center">
  <img src="https://img.shields.io/badge/PROFILE-Code%20Developer-00f5d4?style=for-the-badge&labelColor=0d1117" alt="Profile" />
  <img src="https://img.shields.io/badge/FROM-Code%20Developer-7c3aed?style=for-the-badge&labelColor=0d1117" alt="From" />
  <a href="https://t.me/woxtar" target="_blank">
    <img src="https://img.shields.io/badge/TELEGRAM-@woxtar-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
</div>

---

### `~/rishurever.js`

```javascript
const rishurever = {
  name: "RISHUREVER",
  profile: "Code Developer",
  from: "Code Developer",
  about: {
    age: 18,
    origin: "Bihar",
    education: "College Student"
  },
  telegram: "@woxtar",
  works: [
    "IM CODE DEVELOPER",
    "ALWAYS ONLINE IN TG",
    "ALL TYPE OF CODE AVAILABLE",
    " MY BROTHER NAME IS SHIVAM",
    "MY FAMOUS APP IS MY OWN YOUTUBE"
  ],
  message: "THANK YOU"
};

function showProfile(dev) {
  console.log(`Name: ${dev.name}`);
  console.log(`Profile: ${dev.profile} | From: ${dev.from}`);
  console.log(`Age: ${dev.about.age} | From: ${dev.about.origin} | Study: ${dev.about.education}`);
  console.log(`Telegram: ${dev.telegram}`);
  dev.works.forEach((work) => console.log(`- ${work}`));
  console.log(dev.message);
}

showProfile(rishurever);

# HR Interview Practice Bot

Maine ye project placement prep ke liye banaya. HR round mein STAR method se answer dena mujhe mushkil lagta tha, to socha ek chhota bot bana doon jo mere answers check kare.

**Live link:** https://rishav07raj.github.io/hr-interview-practice/

## Kya kar sakta hai

- Internship ya Placement, dono ke liye alag questions
- Resume ka `.txt` file upload kar sakte ho. Phir pehla question usi resume ke project pe hota hai
- Har answer ko 5 mein se score milta hai
- `hint` likho to STAR ka short reminder milta hai, `next` likho to question skip ho jata hai

## Score kaise hota hai

Ye koi AI nahi hai. Bas kuch keywords aur patterns check karta hai:

- Length theek hai ya nahi (40 se 180 words)
- Situation bataya ya nahi ("when", "during" jaise words)
- Task ("my role", "responsible for" jaise)
- Action ("I built", "I led" jaise)
- Result (koi outcome ya number)

Agar "we" zyada use kiya ya "um" jaise filler words aaye, to uska note bhi milta hai.

## Kaise chalaye

Repository se `index.html` download karo aur browser mein khol do. Koi install karne ki zaroorat nahi.

## Questions badalne ho to

`index.html` mein `<script>` ke upar `placementQuestions` aur `internshipQuestions` naam ki lists hain. Wahan apne questions daal do.

## Aage kya add karna hai

- Scores browser mein save karna, taki refresh karne pe na jaye
- Real AI feedback
- "Tell me about yourself" wala question

## Screenshot

![Screenshot](screenshot.png)

---

Built with HTML, CSS aur JavaScript. Fonts Google Fonts se liye hain. Minecraft ka official logo use nahi kiya, bas pixel style hai.v


let levels = [
{name:"مبتدئ",min:0,next:100},
{name:"فضي",min:100,next:300},
{name:"ذهبي",min:300,next:600},
{name:"ماسي",min:600,next:1000},
{name:"ملك الجواهر",min:1000,next:1000}
];

let current = levels.findLast
  ? levels.findLast(x => data.points >= x.min)
  : [...levels].reverse().find(x => data.points >= x.min);

document.getElementById("levelName").textContent =
"🏆 " + current.name;

let progress = current.next === current.min
  ? 100
  : Math.min(100, (data.points-current.min) /
    (current.next-current.min)*100);

document.getElementById("levelProgress").style.width =
progress + "%";

document.getElementById("levelInfo").textContent =
current.name === "ملك الجواهر"
? "وصلت إلى أعلى مستوى!"
: data.points + " نقطة — تحتاج " +
(current.next-data.points) + " نقطة للمستوى التالي";

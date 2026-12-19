# BUI-MINH-TRAVEL-
const seatConfig=[
['VVIP','A Center','A',20,1],['VIP','A/B','B',24,2],['VIP','A/B','C',24,2],['VIP','A/B','D',24,2],
['CAT 1','C Center','E',28,2],['CAT 1','C Center','F',28,2],['CAT 1','C Center','G',28,2],['CAT 1','C Center','H',28,2],
['CAT 2','D Left/Right','I',24,3],['CAT 2','D Left/Right','J',24,3],
['CAT 3','Center','K',28,3],['CAT 3','Center','L',28,3],['CAT 3','Center','M',28,3],['CAT 3','Center','N',28,3],
['CAT 4','Center','O',30,4],['CAT 4','Center','P',30,4],['CAT 4','Center','Q',30,4],['CAT 4','Center','R',30,4],
['CAT 5','Upper','S',32,4],['CAT 5','Upper','T',32,4],['CAT 5','Upper','U',32,4],['CAT 5','Upper','V',32,4],
['CAT 5','Upper','W',32,4],['CAT 5','Upper','X',32,4],['CAT 5','Upper','Y',32,4],['CAT 5','Upper','Z',32,4],
['Balcony','Balcony','BA',30,5],['Balcony','Balcony','BB',30,5],['Balcony','Balcony','BC',30,5],['Balcony','Balcony','BD',30,5],
['FMT','Front','A',22,1]
];
seatMap.innerHTML=seatConfig.map(([cat,sec,row,total,gate])=>{
let seats='';
for(let i=1;i<=total;i++){
if(i==Math.floor(total/2)+1)seats+='<span class="aisle">AISLE</span>';
let beautiful=(cat=='VVIP'&&i>=5&&i<=12)||(cat=='FMT')||i==1||i==total;
seats+=`<button class="seat ${beautiful?'beautiful':''}" onclick="pickSeat(this,'${cat}','${sec}','${row}',${i},${gate})">${String(i).padStart(2,'0')}</button>`;
}
return `<div class="seatRow"><span class="rowName">${cat} • Row ${row}</span>${seats}</div>`;
}).join('')+
`<p><b>Floor Standing:</b> F1/F2 số 001-500 &nbsp; <b>GA Standing:</b> GA1/GA2 số 001-1000 &nbsp; <b>Box:</b> LB1-LB10, UB1-UB10, Seat 01-08</p>`;
function pickSeat(el,cat,sec,row,seat,gate){
document.querySelectorAll('.seat').forEach(x=>x.classList.remove('selected'));
el.classList.add('selected');
seatInfo.innerHTML=`<b>${cat}</b> | Section ${sec} | Row ${row} | Seat ${String(seat).padStart(2,'0')} | Gate ${gate} | View đẹp | Thanh toán đủ 100%`;
}
<!doctype html><html><head><meta charset="utf-8"><title>Генератор иконок</title></head>
<body><button onclick="gen()" style="font-size:20px;padding:10px 20px">Скачать иконки</button>
<script>
function rr(x,a,b,w,h,r){x.beginPath();x.moveTo(a+r,b);x.arcTo(a+w,b,a+w,b+h,r);x.arcTo(a+w,b+h,a,b+h,r);x.arcTo(a,b+h,a,b,r);x.arcTo(a,b,a+w,b,r);x.closePath();}
function makeIcon(size,scale){
  const c=document.createElement('canvas');c.width=c.height=size;const x=c.getContext('2d');
  const g=x.createLinearGradient(0,0,size,size);g.addColorStop(0,'#0b1626');g.addColorStop(1,'#173a5e');
  x.fillStyle=g;rr(x,0,0,size,size,size*0.22);x.fill();
  x.save();x.translate(size/2,size/2);const R=size*0.5*scale;
  x.strokeStyle='#e8f3ff';x.lineWidth=size*0.045;x.lineCap='round';
  for(let i=0;i<6;i++){x.rotate(Math.PI/3);
    x.beginPath();x.moveTo(0,0);x.lineTo(0,-R);x.stroke();
    x.beginPath();
    x.moveTo(0,-R*.55);x.lineTo(R*.22,-R*.75);x.moveTo(0,-R*.55);x.lineTo(-R*.22,-R*.75);
    x.moveTo(0,-R*.8);x.lineTo(R*.16,-R*.95);x.moveTo(0,-R*.8);x.lineTo(-R*.16,-R*.95);
    x.stroke();}
  x.restore();
  [['#ffd66b',.2],['#78d7ff',.35],['#ff8297',.5],['#ffd66b',.65],['#78d7ff',.8]].forEach(([col,t])=>{
    x.beginPath();x.arc(size*t,size*.12,size*.022,0,7);x.fillStyle=col;x.fill();});
  return c;
}
function dl(c,n,ms){setTimeout(()=>{const a=document.createElement('a');a.download=n;a.href=c.toDataURL('image/png');a.click();},ms);}
function gen(){dl(makeIcon(192,.34),'icon-192.png',0);dl(makeIcon(512,.34),'icon-512.png',400);dl(makeIcon(512,.26),'icon-maskable-512.png',800);}
</script></body></html>

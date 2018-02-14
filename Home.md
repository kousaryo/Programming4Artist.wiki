var a =0;
var b =0;
var speed=1;
var speedb=1;
function setup() {
    createCanvas(1200,800);
    //pixelDensity(1);
}

function draw() {
    
    background(255+a, 245-a, 204);
//    var x = 170;
//    var y = 200;
//    loadPixels();
//    for(var y= 0; y<height;y++){
//    for(var x =0; x<width;x++){
//        var index = (x+y*width)*4;
//        pixels[index+0]=0;
//        pixels[index+1]=random(255);
//        pixels[index+2]=y;
//        pixels[index+3]=255;
//        
// 
//    }
//    }
    
   updatePixels();
    
    if(a>150||b>250){
       speed= -speed;
        speedb=-speedb;
    }a=a+speed;
    b=b+speedb;
        if(a<0||b<0){
            speed=0;
            speedb=0;
        }
    noStroke();
        fill(241,196,15+a);
    triangle(a+50, b+118, 80-a, a+110, a+75, b+140);//ear
    fill(185,a+119,14);
    beginShape();
    vertex(a+80,b+110);//1 ear
    vertex(130,b+130);//2 ear
    vertex(a+135,b+150);//3 ear
    vertex(a+75,b+140);//4 ear
    endShape(CLOSE);
    
    fill(185, a+129, 16+a);
    triangle(a+130, b+130, a+145, b+110, a+165, b+112);
    
    
    fill(a+173, 117, 5);
    triangle(130, 130-a, 165, 112-a, 160, 145);
    fill(211-a, 147-a, 18);
    beginShape();
    vertex(130-a, 130);//1
    vertex(a+160, 145);//2
    vertex(165-a, a+170);//3
    vertex(135, 150);//4
    endShape(CLOSE);
    fill(189+a, 131, 15+a);
    triangle(135, a+150, 165, 170, 130, 225);
    fill(211, 147, 18);
    triangle(a+125,148,135, 150, a+130, 225);
    fill(178-a, 119, 1);
    triangle(160,145-a,210,163,165,170-a);//left eye
    fill(164-a,113,a+25);
    triangle(165,170,210,163,188,200);
    fill(173, 117, 5);
    triangle(188,200,210,163,225,220);
    fill(195, 131, 4);
    triangle(188,a+200,225,220,194,250);
    fill(a+177, 113, 2+a);
    beginShape();
    vertex(165, 170);
    vertex(188,a+200);
    vertex(194,250);
    vertex(a+130, 225);
    endShape(close);
    fill(202, 135, 2+a);
    triangle(194,250,225,220,220,253);
    
    fill(185,119,14+a);
    triangle(145,110,150,50, 165,112);//horn
    fill(177,113,2)
    triangle(150,50,166,a+58,165,112);//horn
    fill(226, 182, 106);
    triangle(a+150,50,161,48, 166,58);//horn
    fill(217-a, 161-a, 63+a);
    triangle(166,58,185,a+120,165,112);//horn
    
    fill(217-a, 161-a, 63+a);
    triangle(195,119,225,65,230,70);//horn
    fill(221, 171, 85);
    triangle(195,119,a+230,70,215,119);//horn
    fill(255, 213, 26);
    triangle(230,70,a+225,120,215,119);//horn
    fill(255, 227, 102);
    triangle(a+230,70,233,68,225,120);//horn
    fill(255, a+250, 179);
    triangle(225,65,233,68,230,70);//horn
    
    fill(252, 226, 79);
    triangle(a+165,112,185,120,160, 145);//forehead
    fill(226, 193, 3);
    triangle(160, 145,185,120,220,130);//forehead
    fill(255, 228, 0);
    triangle(185,120,210,a+118,220,130);//forehead
    fill(226, 170, 3);
    triangle(160,a+145,220,130,210,163);//forehead
    fill(a+255, 248, 0);
    triangle(220,130,235,166,210,163);//forehead
    fill(253, 249, 180);
    triangle(220,130,250,150,235,166);//forehead
    
    fill(255, 248, a+0);
    triangle(210,118,225,120,220,130);//headtop
    triangle(225,120,250,150,220,130);//headtop
    
    fill(255, a+248, 0);
    triangle(250,150,245,182,235,166);//right eye
    
    fill(255, 248, 0);
    triangle(238,138,a+249,122,249,155);//right ear
    fill(255, 228, 0);
    triangle(249,122,280,135,249,155);//right ear
    
    fill(241, a+186, 50-a);
    triangle(194,250,220,253,221,280);//mouth
    fill(a+241, a+206, 50);
    triangle(220,253,265,280,221,280);//mouth
    fill(241-a, 216+a, 50);
    beginShape();//mouth
    vertex(225,a+220);
    vertex(255,225);
    vertex(a+265,280);
    vertex(220,253);
    endShape(close);//mouth
    fill(241, a+236, 50);
    triangle(255,225,a+290,250,265,280);//mouth
    fill(255, 248, 0);
    triangle(265,a+280,290,250,275,278);//mouth
    
    fill(228-a, 191+a, 27-a);
    triangle(210,163,255,225,225,220);//face
    fill(255, 238, 0);
    triangle(210,a+163,a+235,166,255,225);//face
    fill(255, 254, 179);
    triangle(235,a+166,290,250,255,225);//face
    
    fill(237-a, a+199, 94-a);
    beginShape();//neck
    vertex(130, a+225);
    vertex(174,243);
    vertex(165,255);
    vertex(129,240);
    endShape(close);
    
    fill(188, 125, 16-a);
    triangle(129-a,240-a,165,255-a,135,350-a);//neck
    fill(227, 182, 2);
    triangle(135,350,a+165,a+255,155,415);//neck
    fill(254, 239, 77);
    triangle(165,255,175,350,155,415);//neck
    fill(253, 246, 104);
    triangle(165,255, 174,243,175,350);//neck
    fill(202+a, 132, 2-b);
    beginShape();//neck
    vertex(95-a, 385);
    vertex(129,240);
    vertex(135,350-b);
    vertex(98+b,460);
    endShape(close);
    fill(202-a, 152-a, a+2);
    triangle(98,460,135+b,350-a,155,415);//neck
    fill(231, 204, 18);
    triangle(98,a+460,155,a+415,140,490);//neck
    fill(252-a, 222, a+29);
    triangle(a+140,490,155,415,170,a+435);//neck
    fill(253-a, 233-a, 104);
    triangle(a+155,a+415,175,350,a+170,435);//neck
}
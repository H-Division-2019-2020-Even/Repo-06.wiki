void setup() {
  // put your setup code here, to run once:
pinMode(2,INPUT);/*LED LIGHT*/
pinMode(3,OUTPUT);/*DC motor 1:pins 3 and 4*/
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);/*DC motor 2:pins 5 and 6*/
pinMode(6,OUTPUT);
pinMode(7,OUTPUT);/*DC motor 3:pins 7 and 8*/
pinMode(8,OUTPUT);
pinMode(9,OUTPUT);/*DC motor 4:pins 9 and 10*/
pinMode(10,OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
int IR=digitalRead(2);
int x=1,y=0;

digitalWrite(2,HIGH);/*LED TURNS ON WHEN THE SYSTEM STARTS*/

digitalWrite(3,HIGH);/*MOTOR 1(FOR DOUGH PUSH) TURNS ON WHEN SYSTEM STARTS*/
digitalWrite(4,LOW);

digitalWrite(5,HIGH);/*MOTOR 2(FOR CUTTING AND SHAPING ACTION)TURNS ON WHEN SYSTEM STARTS*/
digitalWrite(6,LOW);

digitalWrite(7,LOW);/*MOTOR 3(FOR CUTTING AND SHAPING ACTION) TURNS ON WHEN SYSTEM STARTS*/
digitalWrite(8,HIGH);


 while(x=1)
{
 if(IR==1)
 {
  y=y+1;/*WHEN THE IR SENSOR SENSES THE PEDHA THE COUNT OF THE PEDHA IS DONE*/
 }
 }
 while(y>=1)/*WHEN THE IR SENSOR SENSES THE FIRST PEDHA THEN MOTOR 4 STARTS*/
 {
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
 }
 
}



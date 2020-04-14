##  void setup() {
  Serial.begin(9600);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(11,OUTPUT);
  pinMode(12,OUTPUT);
  pinMode(13,OUTPUT);
  Serial.println("Enter a to move left and b to move right\nd to rotate clockwise and e for anticlockwise\n f to strike and g to stop"); 
}

## void loop() 
{
  if(Serial.available())
  {
  char c =Serial.read();
     if(c=='a')
      {
        //Bot moves right side
        digitalWrite(8,HIGH);
        digitalWrite(9,LOW);
        digitalWrite(10,LOW);
        digitalWrite(11,LOW);
        digitalWrite(12,LOW);
        digitalWrite(13,LOW);
        Serial.println("Moving left");
       }
     else if(c=='b')
       {
        //Bot moves left side
        digitalWrite(8,LOW);
        digitalWrite(9,HIGH);
        digitalWrite(10,LOW);
        digitalWrite(11,LOW);
        digitalWrite(12,LOW);
        digitalWrite(13,LOW);
        Serial.println("Moving right");
       }

     else if(c=='d')
       {
        //Hnad turns in clockwise direction
        digitalWrite(8,LOW);
        digitalWrite(9,LOW);
        digitalWrite(10,HIGH);
        digitalWrite(11,LOW);
        digitalWrite(12,LOW);
        digitalWrite(13,LOW);
        Serial.println("Moving clockwise");
       }
     else if(c=='e')
       {
        //Hand changes its direction to anticlockwise
        digitalWrite(8,LOW);
        digitalWrite(9,LOW);
        digitalWrite(10,LOW);
        digitalWrite(11,HIGH);
        digitalWrite(12,LOW);
        digitalWrite(13,LOW);
        Serial.println("Moving Anticlock");
       }
     else if(c=='f')
       {
        //Bot strikes the striker
        digitalWrite(8,LOW);
        digitalWrite(9,LOW);
        digitalWrite(10,LOW);
        digitalWrite(11,LOW);
        digitalWrite(12,HIGH);
        digitalWrite(13,LOW);
        Serial.println("Striking the striker");
       }
     else if(c=='g')
       { 
        //All motors stop working
         digitalWrite(8,LOW);
         digitalWrite(9,LOW);
         digitalWrite(10,LOW);
         digitalWrite(11,LOW);
         digitalWrite(12,LOW);
         digitalWrite(13,LOW);
         Serial.println("All motors have stopped");
      }
   }
}
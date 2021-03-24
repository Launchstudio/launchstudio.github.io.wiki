                       # Waffle launch API access
The main reason for this published wiki is because it gives Waffle 360's launch studio capabilities to access web serial API by google . by this API launch is able to connect to your waffle device via serial cable , classic web bluetooth , and other serial related connection methods . Try to use the Github page for this repo to see a demo example upload this code to your arduino then connect your board via web serial or bluetooth (Classic) then in the input bar type 0 or 1 . Uncomment the lines if you want to send async data towards the demo >>
   **  
byte incomingByte[1];

void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN , OUTPUT);
}

void loop() {
  if (Serial.available() > 0) {
    int serialMessage = Serial.parseInt();
    if(serialMessage == 1) {
      //Serial.println("On");
      digitalWrite(LED_BUILTIN, HIGH);
    } else if(serialMessage == 0) {
      //Serial.println("Off");
      digitalWrite(LED_BUILTIN, LOW);
    }
  }
}**



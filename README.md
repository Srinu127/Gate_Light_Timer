//# Gate_Light_Timer
//Without any cloud app just use of esp32 or esp8266 for any Home Appliances turn ON and OFF automatically.

#include <ESP8266WiFi.h>
#include <time.h>

// WiFi credentials
const char* ssid = "JioFiber-sRUtN";
const char* password = "cg071054";

//const char* ssid = "Srinu";
//const char* password = "12345678";



// Relay control pin
#define RELAY_PIN D2
int LED = D1; // wifi LED 
// Most 5V relay modules are Active LOW
#define RELAY_ON  LOW
#define RELAY_OFF HIGH

// India Standard Time (UTC +5:30)
const long GMT_OFFSET = 19800;
const int DAYLIGHT_OFFSET = 0;

void setup() {
  Serial.begin(115200);

  // Keep relay OFF during startup
  digitalWrite(RELAY_PIN, RELAY_OFF);
  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, RELAY_OFF);
  pinMode(LED, OUTPUT);
  Serial.println();
  Serial.println("Daily Bulb Timer Starting...");

  // Connect WiFi
  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    digitalWrite(LED, 0);
  }

  Serial.println();
  digitalWrite(LED, 1);
  Serial.println("WiFi Connected!");

  // Configure Indian time using NTP
  configTime(GMT_OFFSET, DAYLIGHT_OFFSET,
             "pool.ntp.org", "time.nist.gov");

  Serial.println("Synchronizing time...");

  // Wait for valid time
  time_t now = time(nullptr);

  while (now < 1700000000) {
    delay(500);
    Serial.print(".");
    now = time(nullptr);
  }

  Serial.println();
  Serial.println("Time synchronized!");
}

void loop() {

  time_t now = time(nullptr);
  struct tm* timeinfo = localtime(&now);

  if (timeinfo == nullptr) {
    digitalWrite(RELAY_PIN, RELAY_OFF);
    delay(1000);
    return;
  }

  int currentHour = timeinfo->tm_hour;
  int currentMinute = timeinfo->tm_min;

  int currentTime = currentHour * 60 + currentMinute;

  // 5:50 PM = 17:50 = 1070 minutes
  //int onTime = 17 * 60 + 50;

  // 11:00 PM = 23:00 = 1380 minutes
 // int offTime = 23 * 60;
 //////////////////////////////
  int onTime = 17 * 60 + 50;
  // 11:00 PM = 23:00 = 1380 minutes
  int offTime = 23 * 60  ;

  

  if (currentTime >= onTime &&
      currentTime < offTime) {

    digitalWrite(RELAY_PIN, RELAY_ON);
    Serial.println("BULB STATUS: ON");

  } else {

    digitalWrite(RELAY_PIN, RELAY_OFF);
    Serial.println("BULB STATUS: OFF");

  }

  Serial.printf("Time: %02d:%02d\n",
                currentHour, currentMinute);

  delay(5000);
}

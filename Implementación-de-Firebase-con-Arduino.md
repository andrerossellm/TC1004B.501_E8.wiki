Dadas las instrucciones correspondientes a la implementación de la base de datos con la placa de desarrollo ESP32, se deberá: Escribir en una base de datos de Firebase la lectura de cinco variables físicas diferentes, usando el ESP32. Además, que muestre en un display de siete segmentos el valor del elemento numero. Sí el elemento en numero es mayor a nueve, el display de siete segmentos debe marcar “-”.

Las librerías a utilizar se declaran en el header del documento .ino de la siguiente manera:
```
#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>  
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"
#include "DHT.h"
```

Ya que el ESP-32 necesita conectarse a una red WiFi para actualizar las variables físicas en la base de datos estaremos empleando la librería **WiFi.h** y **Firebase_ESP_Client.h** . Así mismo, los addons **TokenHelper.h** y **RTDBHelper.h** se incluyen para facilitar el proceso de establecer conexión con la base de datos. Para hacer uso del sensor DHT11 debemos incluir la librería **DHT.h**.

En las siguientes líneas se definen los pines a utilizar de la placa de desarrollo junto con un identificador:
```
#define TRIG_PIN 23
#define ECHO_PIN 22
#define FLAMA_PIN 17
#define S_MOV_PIN 19
#define DHTPIN 4
```

![61mNlk2O0-L _AC_SX679_](https://user-images.githubusercontent.com/94081159/203936819-7d6b1994-f536-4fc8-8fdf-ac5a45f1b5bc.jpg)


Para la implementación del display de 7 segmentos en el que desplegaremos la variable _número_ de la base de datos, es necesario declarar los pines de la placa de desarrollo correspondientes a los segmentos que se iluminarán. En las siguientes líneas se declara el arreglo de números sobre el que se iterará para definir los pines en modo OUTPUT en la función setup() y los arreglos correspondientes a los valores de pin para formar el número capturado desde la base de datos.

```
//Se declaran los pines a usar para el display
int LEDs[] = {25,16,5,18,21,3,1};
//25 g, 16 f, 5 e, 18 d, 3 c, 21 b, 1 a

// Se declaran los arreglos que forman los dígitos
int zero[] = {0, 1, 1, 1, 1, 1, 1};   // cero
int one[] = {0, 0, 0, 0, 1, 1, 0};   // uno
int two[] = {1, 0, 1, 1, 0, 1, 1};   // dos
int three[] = {1, 0, 0, 1, 1, 1, 1};   // tres
int four[] = {1, 1, 0, 0, 1, 1, 0};   // cuatro 
int five[] = {1, 1, 0, 1, 1, 0, 1};   // cinco
int six[] = {1, 1, 1, 1, 1, 0, 1};   // seis
int seven[] = {0, 0, 0, 0, 1, 1, 1};   // siete
int eight[] = {1, 1, 1, 1, 1, 1, 1}; // ocho
int nine[] = {1, 1, 0, 1, 1, 1, 1};   // nueve
int no_number[] = {1, 0, 0, 0, 0, 0, 0};   // numero mayor a nueve
```

Se declaran las variables designadas para almacenar las lecturas de los sensores:
```
//Variables sensor de movimiento
int pinStateCurrent   = LOW;  // Estado actual de la lectura del pin
int pinStatePrevious  = LOW;  // Estado anterior de la lectura del pin

//Variables
int isFlame = HIGH;             // Sensor flama. HIGH significa NO FLAME
bool flama;
bool movimiento;
float duration_us, distance_cm; //Sensor distancia
float h;                        //Sensor DHT
float t;                        //Sensor DHT
float f;                        //Sensor DHT
int numero;                     //Numero de Firebase /readings/numero
```

Para poder establecer conexión con la red declarada y poder publicar las mediciones obtenidas a la base de datos se requiere de las siguientes credenciales:
```
// Credenciales para conectarse a la red bajo protocolo WPA2-Personal
const char* ssid = "LAPTOP-Luis";
const char* password = "lf0602hf";

// Credenciales para el escritura de datos en Firebase
#define USER_EMAIL "a01735939@tec.mx"
#define USER_PASSWORD "a01735939"

// API Key de la DB en Firebase
#define API_KEY "AIzaSyC6y5rPcMl6RU7kMSaSRhd4m6ccrF0siNs"//AIzaSyAjjTHMIV0y394tayvijhU-aVVcKdkIZxU

// Definimos el URL de la base de datos
#define DATABASE_URL "https://pipin-ca62a-default-rtdb.firebaseio.com/"

//Define Firebase Data object
FirebaseData fbdo;

FirebaseAuth auth;
FirebaseConfig config;

unsigned long sendDataPrevMillis = 0;
int intValue;
float floatValue;
// Valor booleano para evaluar el inicio de sesion exitoso
bool signupOK = false;
```

Previo a la ejecución de la función loop(), la función setup() se encarga de inicializar las variables, establecer las modalidades de los pines y empezar a utilizar las librerías declaradas. 
```
void setup() {
  Serial.begin(115200);       // Se incializa el puerto serial con tasa de informacion en 115200 bits/segundos
  dht.begin();                // Se inicializa la lectura del sensor DHT11
  delay(10);                  // Delay

  // Se configura TRING_PIN como output
  pinMode(TRIG_PIN, OUTPUT);
  // Se configura TRING_PIN como input
  pinMode(ECHO_PIN, INPUT);

  // Se inicializan los pines del display como salida 
  for (int i = 0; i<7; i++) pinMode(LEDs[i], OUTPUT);

  Serial.println();
  Serial.print("Connecting to ");
  // Se imprime el ssid de la red declarada
  Serial.println(ssid);
  // Se imprime el direccion MAC de la red declarada
  Serial.print("MAC >> ");
  Serial.println(WiFi.macAddress());
  Serial.printf("Connecting to WiFi: %s ", ssid);
  // Se inicializa la conexion a Internet con las credenciales declaradas
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
      delay(500);
      Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
  // Se asigna la variable API_KEY a config.api_key
  config.api_key = API_KEY;
  // Se asigna la variable DATABASE_URL a config.database_url
  config.database_url = DATABASE_URL;
  // Se verifica que el loggeo con la DB haya sido exitoso
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }
  /* Assign the callback function for the long running token generation task */
  config.token_status_callback = tokenStatusCallback; //see addons/TokenHelper.h
  // Se inicializa Firebase con las credenciales declaradas anteriormente
  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
}
```



El sensor de humedad y temperatura 
```
// Se define el tipo de sensor a utilizar
#define DHTTYPE DHT11  
DHT dht(DHT_PIN, DHTTYPE);
```
# Contenido:
* [Sensor de distancia](#acerca-de-sensor-de-distancia)
* [Sensor de flama](#acerca-de-sensor-de-flama)
* [Sensor de temperatura y humedad](#acerca-de-sensor-de-temperatura-y-humedad)
* [Sensor de movimiento](#acerca-de-sensor-de-movimiento)

## Sensor de distancia
Para realizar la medición de la distancia comprendida entre el conjunto de sensores y el objeto de interés se empleó el componente HC-SR04. Este, junto con el código correspondiente y la definición de los pines en la placa de desarrollo, proporciona un valor de interpretación numérica al registrar el tiempo que tarda una señal ultrasónica emitida en rebotar y ser captada por un receptor. A continuación se incluye fragmento de código necesario para la obtención de la distancia en centímetros.
```arduino
#define TRIG_PIN 23 // ESP32 pin GIOP23 connected to Ultrasonic Sensor's TRIG pin
#define ECHO_PIN 22 // ESP32 pin GIOP22 connected to Ultrasonic Sensor's ECHO pin

float duration_us, distance_cm;

void setup() {
  // begin serial port
  Serial.begin (9600);

  // configure the trigger pin to output mode
  pinMode(TRIG_PIN, OUTPUT);
  // configure the echo pin to input mode
  pinMode(ECHO_PIN, INPUT);
}

void loop() {
  // generate 10-microsecond pulse to TRIG pin
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // measure duration of pulse from ECHO pin
  duration_us = pulseIn(ECHO_PIN, HIGH);

  // calculate the distance
  distance_cm = 0.017 * duration_us;

  // print the value to Serial Monitor
  Serial.print("distance: ");
  Serial.print(distance_cm);
  Serial.println(" cm");

  delay(500);
}
```

## ¿Cómo se configuró la base de datos?
Empezar a trabajar con la herramienta como lo hemos hecho es muy sencillo. Partiendo de la [pantalla inicial](https://firebase.google.com/), somos recibidos con la opción de **comenzar**:
![imagen](https://user-images.githubusercontent.com/92490116/201823649-5fb29659-e79b-4024-b7a1-cb69ca9c97ca.png)
Continuando con este proceso, debemos **Crear un proyecto**, lo que nos pedirá asignar un nombre, que identificará al proyecto en general. Después de continuar, otorgando los permisos requeridos, el proyecto se crea bajo nuestra cuenta y se nos redirige automáticamente a la consola.
![imagen](https://user-images.githubusercontent.com/92490116/201824447-1dc018bc-8185-44d9-89a9-3ff174365037.png)
Desde aquí podemos implementar las funcionalidades de nuestro interés, que se encuentran en la barra lateral, dentro de la opción de **compilación**. 
### Realtime database
![imagen](https://user-images.githubusercontent.com/92490116/201825327-aabc990c-2728-4164-9a7e-fe89c9a5597f.png)
Inauguramos la base de datos con el botón indicado, aceptando la ubicación en Estados Unidos y comenzando en modo de prueba. Una vez se ha dado de alta, necesitamos modificar las reglas para habilitar la lectura y escritura de la base de datos, cabe recalcar que hay que publicar los cambios.
![imagen](https://user-images.githubusercontent.com/92490116/201825582-393fcaac-aaeb-4de4-936d-3ece2ee21322.png) 
### Authentication
Después de comenzar la autenticación, debemos de dar de alta dos usuarios, uno identificado por correo y contraseña y otro anónimo para poder hacer cambios a la base de datos desde un script en python (véase Fyrebase) o desde la placa ESP32, que sería el caso anónimo. Estas configuraciones se encuentran en el siguiente apartado:
![imagen](https://user-images.githubusercontent.com/92490116/201826397-04221cec-18a1-4c5f-9414-cd1abd58d9d5.png)
Ambas opciones son fáciles de agregar y solo requieren de un par de clics para aceptar las condiciones, el resultado final debe ser el siguiente:
![imagen](https://user-images.githubusercontent.com/92490116/201826548-18334021-0112-4df2-91fb-f3fc16030e3d.png)
Con esto se finaliza toda la preparación que se debe realizar para la base de datos. 
## Acceso a la base de datos
La información relativa al acceso de la base de datos se encuentra bajo el apartado general de la configuración del proyecto, en nuestro caso corresponde a la siguiente información:
 
  apiKey: "AIzaSyC6y5rPcMl6RU7kMSaSRhd4m6ccrF0siNs",

  authDomain: "pipin-ca62a.firebaseapp.com",

  projectId: "pipin-ca62a",

  storageBucket: "pipin-ca62a.appspot.com",

  messagingSenderId: "272936523214",

  appId: "1:272936523214:web:87a26d7bdd965f2bd3479f",

  measurementId: "G-9YW4HNKKNK",

  link: "https://pipin-ca62a-default-rtdb.firebaseio.com/"
## Estructura de la base de datos:
![imagen](https://user-images.githubusercontent.com/92490116/202607069-efab1783-e622-403e-ade2-b1fb1297b06f.png)
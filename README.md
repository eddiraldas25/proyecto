# proyecto
#include <Wire.h> 
#include <LiquidCrystal_I2C.h>

// Ajuste a 16 columnas y 4 filas
LiquidCrystal_I2C lcd(0x27, 16, 4);

const int leds[] = {2, 3, 4}; 
const int botones[] = {6, 7, 8};
const int buzzer = 10; 

int puntaje = 0;
int record = 0;
int volumen = 100; 
long tiempoInicial = 1500; 
long tiempoLimite = tiempoInicial; 

void setup() {
  lcd.init();
  lcd.backlight();
  for (int i = 0; i < 3; i++) {
    pinMode(leds[i], OUTPUT);
    pinMode(botones[i], INPUT_PULLUP);
  }
  pinMode(buzzer, OUTPUT);
  
  // INICIO PERSONALIZADO EN 4 LÍNEAS
  lcd.setCursor(0, 0);
  lcd.print("  EDDIR ALDAS   "); // Línea 1
  lcd.setCursor(0, 1);
  lcd.print("PROGRAMACION GR3"); // Línea 2
  lcd.setCursor(0, 2);
  lcd.print("    PROYECTO    "); // Línea 3
  lcd.setCursor(0, 3);
  lcd.print(" ATRAPA EL LED  "); // Línea 4
  
  delay(2500);
  menuInicio();
}

// SONIDO: Trombón Triste
void efectoPerderTiempo() {
  for (int i = 0; i < 3; i++) {
    analogWrite(buzzer, volumen); delay(180);
    analogWrite(buzzer, 0); delay(60);
  }
  for (int f = volumen; f > 0; f--) {
    analogWrite(buzzer, f); delay(15);
  }
  analogWrite(buzzer, 0);
}

// SONIDO: Botón Incorrecto
void efectoBotonMal() {
  analogWrite(buzzer, 150); delay(150);
  analogWrite(buzzer, 0);   delay(100);
  analogWrite(buzzer, 150); delay(400);
  analogWrite(buzzer, 0);
}

void menuInicio() {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("--- ESPERANDO --");
  lcd.setCursor(0, 1);
  lcd.print("APLASTA CUALQUIER");
  lcd.setCursor(0, 2);
  lcd.print("BOTON P' INICIAR");
  lcd.setCursor(0, 3);
  lcd.print("----------------");
  
  while(digitalRead(botones[0]) == HIGH && digitalRead(botones[1]) == HIGH && digitalRead(botones[2]) == HIGH) {
    delay(10);
  }
  
  analogWrite(buzzer, volumen); delay(100); analogWrite(buzzer, 0);
  lcd.clear();
  lcd.setCursor(0, 1);
  lcd.print("  ¡PREPARATE!   ");
  delay(800);
}

void loop() {
  int actual = random(0, 3);
  lcd.clear();
  
  // Interfaz de juego en 16x4
  lcd.setCursor(0, 0);
  lcd.print("SCORE : " + String(puntaje));
  lcd.setCursor(0, 1);
  lcd.print("RECORD: " + String(record));
  lcd.setCursor(0, 2);
  lcd.print(">> DALE AL LED <<");
  lcd.setCursor(0, 3);
  lcd.print("----------------");
  
  digitalWrite(leds[actual], HIGH);
  long inicio = millis();
  bool exito = false;
  bool falloPorBotonEquivocado = false;

  while (millis() - inicio < tiempoLimite) {
    for (int i = 0; i < 3; i++) {
      if (digitalRead(botones[i]) == LOW) {
        if (i == actual) {
          exito = true;
        } else {
          exito = false;
          falloPorBotonEquivocado = true;
        }
        goto salirBucle;
      }
    }
  }

  salirBucle:
  digitalWrite(leds[actual], LOW);

  if (exito) {
    puntaje++;
    if (puntaje > record) record = puntaje;
    analogWrite(buzzer, volumen); delay(80); analogWrite(buzzer, 0);
    tiempoLimite *= 0.95; 
    delay(200);
  } else {
    lcd.clear();
    lcd.setCursor(0, 1);
    if (falloPorBotonEquivocado) {
      lcd.print(" ¡BOTON MAL! ");
      efectoBotonMal(); 
    } else {
      lcd.print(" ¡MUY LENTO! ");
      efectoPerderTiempo(); 
    }
    lcd.setCursor(0, 2);
    lcd.print(" PUNTOS: " + String(puntaje));
    
    delay(1500);
    puntaje = 0;
    tiempoLimite = tiempoInicial; 
    menuInicio();
  }
}

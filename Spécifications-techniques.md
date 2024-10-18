## Frameworks et librairies

- **[PlatformIO](https://docs.platformio.org/en/latest/) :** IDE facilitant le développement de logiciel embarqué, compatible avec de nombreux controlleurs du marché. Facile aussi le débogage et la mise en place de tests unitaires.

- **[FreeRTOS](https://docs.platformio.org/en/stable/frameworks/freertos.html)**: permet la programmation multi-tâches  avec différents niveaux de priorité permettant leur exécution dans un ordre souhaité. Cela répond au besoin de fournir des réponses en temps réel à des événements se produisant dans le monde réel.

- **[M5Stack](https://github.com/m5stack/M5Stack) (inclus M5Core)** : donne accès au matériel intégré des contrôleurs M5Stack Core. Les fonctionnalités de la librairie sont accessible via la classe M5Stack référencé M5. **Exemples :**
```
    - M5.Power // contrôle la batterie
    - M5.Lcd // permet de contrôler l’écran LCD
    - M5.BtnA, M5.BtnB, M5.BtnC // permet de configurer les boutons
    - M5.Speaker // controle de la sortie audio
    - M5.Imu, M5.Mpu6886, M5.Sh200Q (accéléromètre)
```

- **[Module GRBL](https://github.com/m5stack/M5Module-GRBL-13.2/tree/master)** : permet de contrôler le moteur pas à pas selon 3 axes et une vitesse particulière (à noter que le GRBL 13.2 peut contrôler 3 moteurs simultanément). **Exemples :**
```
    - _GRBL_A.setMotor(int x=0, int y=0, int z=0, int speed=300)
    - _GRBL_.sendGcode("G-10")
```


- **[Module GoPlus2](https://github.com/m5stack/M5Stack/tree/master/examples/Modules/GoPLUS2)** : permet de contrôler le servomoteur. **Exemples :**
```
    - Servo_write_angle(SERVO_NUM0, 0)
    - Servo_write_plusewidth(SERVO_NUM0_PW, 2500)
```

- **[M5Unit-UHF-RFID](https://github.com/m5stack/M5Unit-UHF-RFID)** : librairie permettant d’utiliser le lecteur RFID. Exemples :
```
uhf.begin(&Serial2, 115200, 16, 17, false);

if (uhf.readCard(reade_buffer, sizeof(reade_buffer), 0x04, 0, 0x00000000)) {
log("Read OK");
log("Data Content");
for (uint8_t i = 0; i < sizeof(reade_buffer); i++) {
   Serial.printf("%x", reade_buffer[i]);
}
```

* **[WebConfig](https://registry.platformio.org/libraries/gerlech/WebConfig)** : configuration du controller par interface web
  * Typage
  * Persistance (basé sur [SPIFFS](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/spiffs.html))

## Architecture

Architecture globale s'appuyant sur les machines à états. [Schéma Lucid](https://lucid.app/lucidchart/8d2396b8-a6fb-4dba-b231-1b17955e6fb1/edit?viewport_loc=639%2C-601%2C15262%2C8552%2C0_0&invitationId=inv_b90f939d-9997-4453-81a6-074f5a9c208b)

### Système global et ses sous-systèmes

![image](https://github.com/user-attachments/assets/119650ad-9a56-480b-94e8-9b8c4058f717)

### Diagramme d'infrastructure

![infra](https://github.com/user-attachments/assets/26562e1d-e1cf-49ae-8fdb-c2506a8c8cbc)

### Description des états globaux

![global](https://github.com/user-attachments/assets/549f76aa-4336-4ed0-99f2-52e44f445d8a)

### Description des différents états des sous-systèmes

![web interface](https://github.com/user-attachments/assets/8f558632-dd73-48db-9b72-744faea8dd08)

![api client](https://github.com/user-attachments/assets/c7d99df3-9b6a-46d9-af4a-43ab893c23e7)

![motor](https://github.com/user-attachments/assets/dcb09680-b2e7-4be9-b91a-5f3df80261cf)

![servomotor](https://github.com/user-attachments/assets/43d03afd-65db-424f-aeb2-f77eee55263f)

![screen](https://github.com/user-attachments/assets/a2ffeb87-00e0-4817-bdf0-f55283ec0be0)

![rfid](https://github.com/user-attachments/assets/a68c16c0-df9a-4086-81e9-6ccc8b0f8bbe)

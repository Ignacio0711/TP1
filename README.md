# <font color = "red"><center>**Sistemas Operativos para dispositivos moviles**</center> </font>

## Integrantes:
- *Rojas Agustina*
- *Gomez Fernanda*
- *Lazarte Malena*
- *Gutierrez Agustin*
- *Figueroa Ignacio*

## 
Los principales sistemas operativos móviles en la actualidad son Android e iOS. Existen otros como HarmonyOS, pero tienen una participación mucho menor en el mercado.

| <font color="orange">*Caracteristica*</font>|<center><font color="orange">*iOS*</font></center>|<center><font color="orange"> *ANDROID*</font></center> |
| :--- | :--- | :--- | 
| <font color="yellow">**Lenguaje de<br>Programación** |<center> Utiliza Swift y el<br>IDE Xcode<br>exclusivamente en macOS. </center>|<center> Utiliza principalmente Kotlin, que es conciso y seguro, o Java. </center>|
| <font color="yellow">**Entorno de<br>Desarrollo**|<center>Requiere Xcode en equipos macOS|<center>Usa Android Studio, compatible con Windows, Linux y macOS.|
| <font color="yellow">**Fragmentación<br>y Optimización**|<center> Es un ecosistema cerrado. Desarrollar es más sencillo y consistente al optimizar | <center>Enfrenta alta fragmentación de hardware |
| <font color="yellow">**Diseño y Experiencia<br>de Usuario**|<center>Se basa en SwiftUI o UIKit |<center>Android utiliza Jetpack Compose o XML |
| <font color="yellow">**Acceso a APIs**|<center>Utilizan SwiftUI |<center>Emplea Jetpack Compose |

##  <center> <font color="red"> **Desarrollo Nativo** </font> </center> 

El desarrollo nativo se refiere a la creación de aplicaciones utilizando los lenguajes de programación y las herramientas de software (SDK) específicos proporcionados por el fabricante del sistema operativo. A diferencia de otros métodos, el código se compila para ejecutarse directamente sobre el hardware del dispositivo, sin capas de traducción intermedias.

- **Android:**  Utiliza principalmente Kotlin (o Java) bajo el entorno de Android Studio.
-	**iOS:** Utiliza Swift (u Objective-C) bajo el entorno de Xcode.

###  <center> <font color="red"> **Ventajas sobre el Desarrollo Multiplataforma** </font> </center> 

El desarrollo nativo ofrece beneficios críticos en cuatro áreas principales:

- 	**Rendimiento y Eficiencia:** Al interactuar directamente con el procesador del teléfono, las aplicaciones nativas son más rápidas y fluidas. Aprovechan mejor la memoria RAM y la unidad de procesamiento gráfico (GPU), lo que evita retardos (lag) en animaciones y transiciones complejas.


- **Acceso Total al Hardware:** Permite una integración profunda y estable con todos los sensores del dispositivo, como el GPS, la cámara, el acelerómetro, el reconocimiento facial (FaceID/Huella) y el Bluetooth. En el desarrollo multiplataforma, este acceso suele depender de "puentes" de terceros que pueden limitar la funcionalidad o fallar.

- **Experiencia de Usuario (UX) y Diseño:** Las aplicaciones nativas respetan estrictamente las guías de interfaz de cada sistema (Material Design para Android y Human Interface Guidelines para Apple). Esto garantiza que los botones, gestos y menús se comporten de la manera exacta que el usuario espera, mejorando la usabilidad.

- **Actualizaciones y Seguridad:** Los desarrolladores nativos tienen acceso inmediato a las nuevas herramientas y parches de seguridad apenas Google o Apple lanzan una actualización. Además, ofrecen un nivel de protección más alto al poder implementar protocolos de cifrado directamente sobre las funciones del sistema operativo.

## <center>Ventajas del Framework Multiplataformas</center>
| <font color="sky blue">*Ventajas*</font>|<center><font color="sky blue"></font></center>|
| :--- | :--- | 
| <font color="lige.blue">**Mayor rapidez<br>en el desarrollo** |<center> Trabaja en un solo codigo |
| <font color="lige.blue">**Mantenimiento<br>Simplificado**|<center> La corrección de errores y las actualizaciones<br>son más eficientes y coherentes|
| <font color="lige.blue">**Menor Costo**|<center>Se requiere un equipo<br>de desarrollo más pequeño|
| <font color="lige.blue">**Rendimiente cercano<br>al nativo**|<center>Frameworks modernos logran<br>una experiencia de usuario (UI/UX)|

## <font color= "red"><center>**API REST**</font>
Una API REST permite que la aplicación móvil se comunique con un servidor para enviar o recibir datos. Su función es: obtener información (ej: usuarios, productos), enviar datos (ej: formularios, registros), conectar la app con bases de datos o servicios externos. El sistema operativo desde el cual se consume la API es indistinto, ya que puede ser consumida por: Android, iOS, Web, ya que funciona mediante HTTP y datos en formato JSON, que son universales.
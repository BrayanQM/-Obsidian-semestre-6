# TEMA_RED_LAN 
	BRAYAN QUISPE MAMANI
El Ethernet es una coneccion.
Una red LAN, es la coneccion en la que se encuentra en la misma RED, ejemplo, tv, impresora, laptop, el tema de la coneccion de RED LAN, da una mayor VELOCIDAD, La red NAL utiliza transferencia de DATOS, la red nal es conciderada una coneccion mas segura.
	**UN SISTEMA DE ESCRITORIO:**    EN caso de un riesgo de que falle un equipo se utiliza la red LAN usando la direccion IP, el tema de BAKCUP, para configurar una red LAN, MAN , WAN.
**Redes MAN (Red de Área Metropolitana)**:  
Conectan múltiples **LAN** dentro de una ciudad o región metropolitana (5 a 100 km).  Utilizan principalmente **fibra óptica** para ofrecer altas velocidades (10 Mbps a 10 Gbps), baja latencia (1 a 10 ms) y son más eficientes que las WAN. Son comunes en gobiernos locales, grandes empresas y proveedores de servicios para interconectar oficinas o delegacias. 

**Redes LAN (Red de Área Local)**:  
Cubren áreas pequeñas como oficinas, edificios o campus (hasta unos pocos km). Ofrecen **altas velocidades** (100 Mbps a 100 Gbps), **baja latencia** (<1 ms) y bajo costo por dispositivo.  Se basan en tecnologías como **Ethernet** y **Wi-Fi**.  Son ideales para compartir recursos como impresoras, archivos y acceso a internet dentro de una organización. LA red detecta el cable, y cuando lo haga permite la tarnsferencia de datos a una gran velocidad.

**Redes WAN (Red de Área Amplia)**:  
Conectan redes LAN o MAN a grandes distancias (países, continentes). Usan tecnologías como **satélites, fibra óptica y MPLS**, con velocidades variables (64 Kbps a 100 Gbps).  Son más costosas y con mayor latencia (10 a 300 ms), pero permiten la comunicación global. La **internet** es el ejemplo más conocido de una WAN.



---

## Principales topologías LAN

La topologia de red son nodos que influye el rendimiento y la escalabilidad de la red, la red se conocen por nodos,la escalibilidad, la TOPOLOGIA de las redes se le debe a los NODOS, cada NODO, cumple papeles de envio o descarga de PAQUETES, UN CONMUTADOR, PUENTE, REPETIDOR, ENLACES cableado o inalambrico los cable scuacciales los cables de fuibra optica esta dedicada a comunicacion y sudmarino pero tiene limitaciones de velocidades.
**HARDWARE:** es importante el tipo de hardware que se necesita para hacer las conecciones,

---


- **Nodos:** Son los dispositivos de la red (PCs, switches, routers, repetidores, APs). Cada nodo puede **enviar, recibir o reenviar paquetes**.
- **Hardware:** Incluye los equipos de interconexión (switches, hubs, routers, bridges, repetidores) y los medios de transmisión (cables coaxiales, fibra óptica, par trenzado, enlaces inalámbricos).
- **Escalabilidad:** La capacidad de la red para crecer sin perder rendimiento. Depende de la topología y del hardware usado.

---

## Topología Física vs. Topología Lógica

| **Tipo**             | **Definición**                                                                                                                             | **Ejemplo**                                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **Topología Física** | Es la **disposición real** de los cables, dispositivos y conexiones en el espacio. Describe cómo están físicamente conectados los nodos.   | Una red en **estrella** con un switch central y PCs conectadas por cable.                                                   |
| **Topología Lógica** | Es la forma en que los **datos circulan** dentro de la red, independientemente de la disposición física. Describe el flujo de información. | Una red física en estrella puede tener lógica de **bus** si todos los dispositivos comparten el mismo canal de transmisión. |



***TIPOS DE TOPOLOGIA*

| **Topología** | **Descripción**                                                        | **Ventajas**                                                                      | **Desventajas**                                                                                                                                                | **Ejemplo típico**                       |
| ------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **Estrella**  | Todos los dispositivos se conectan a un nodo central (switch o hub).   | Fácil de instalar y administrar. Si un cable falla, solo afecta a un dispositivo. | Si el nodo central falla, toda la red se cae.                                                                                                                  | Oficinas modernas con switches Ethernet. |
| **Bus**       | Todos los dispositivos comparten un único cable (bus).                 | Económica y sencilla de implementar.                                              | Colisiones de datos frecuentes, difícil de escalar. Si el cable principal falla, toda la red se interrumpe.                                                    | Redes antiguas con coaxial.              |
| **Anillo**    | Cada dispositivo se conecta al siguiente formando un círculo cerrado.  | Flujo ordenado de datos, menos colisiones.                                        | Si un nodo falla, puede afectar toda la red. Más difícil de configurar, una red de doble anillo protege el mismo, el segundo siga fluyendo si falla el primero | Algunas redes Token Ring (IBM).          |
| **Malla**     | Cada dispositivo se conecta con varios otros, creando múltiples rutas. | Alta redundancia y confiabilidad. Si un enlace falla, hay rutas alternativas.     | Costosa y compleja de instalar.                                                                                                                                | Centros de datos críticos.               |
| **Árbol**     | Combinación de estrella y bus, con jerarquía de nodos.                 | Escalable y organizado.                                                           | Si falla un nodo superior, afecta a toda su rama.                                                                                                              | Campus universitarios o corporativos.    |


**CONECCION DE ACCES POINT:** la coneccion de un acces point se le hace por cables 

La **conexión punto a punto con cable UTP** es una de las formas más simples de enlazar dos dispositivos dentro de una red LAN. Te explico cómo se realiza:

---

## Tipos de conexión

1. **Directa (con switch o router en medio)**
    
    - Cada dispositivo se conecta al switch/router con un cable UTP recto (straight-through).
    - El switch se encarga de reenviar los paquetes entre ellos.
    - Es la forma más común en topología estrella.
2. **Punto a punto directo (sin switch, solo dos PCs)**
    
    - Se usa un **cable cruzado (crossover)** UTP, donde algunos pares están invertidos para que las tarjetas de red puedan comunicarse directamente.
    - Hoy en día, muchas tarjetas de red modernas soportan **Auto-MDI/MDIX**, lo que significa que aceptan cables rectos y automáticamente corrigen la conexión, eliminando la necesidad del cable cruzado.

---

## Pasos básicos

1. **Preparar el cable**
    
    - Si es conexión directa entre dos PCs antiguas → usar cable cruzado.
    - Si es conexión a través de switch/router → usar cable recto.
2. **Conectar los dispositivos**
    
    - Insertar cada extremo del cable en el puerto RJ45 de los equipos.
3. **Configurar la red**
    
    - Asignar direcciones IP en el mismo rango (ejemplo: PC1 → 192.168.1.10, PC2 → 192.168.1.11).
    - Verificar máscara de subred (255.255.255.0).
4. **Probar la conexión**
    
    - Usar el comando `ping` para comprobar comunicación entre ambos nodos.

---

# 🚤 Planificador Cuántico de Rutas de Dron Marino y Microplásticos (QAOA)

Prototipo industrial híbrido cuántico-clásico desarrollado en **Python, IBM Qiskit (QAOA / QUBO) y Streamlit** para resolver el cuello de botella de autonomía energética en flotas de drones acuáticos no tripulados (**USV**) dedicados a la limpieza portuaria y recogida de microplásticos en la costa de Tarragona.

🔗 **Prueba la aplicación en vivo aquí:** https://proyecto7-dron-marino.streamlit.app/


<img width="1904" height="952" alt="Captura de pantalla 2026-12-02 205835" src="https://github.com/user-attachments/assets/01c31496-f44e-4caa-9ff2-33cc25a8ef8d" />
<img width="1917" height="931" alt="Captura de pantalla 2026-12-02 205850" src="https://github.com/user-attachments/assets/c30a7cfd-f866-4dc4-adc0-a2bb2a83a6bb" />


## 🚀 Capacidades Técnicas e Industriales
* **Optimización Hidrodinámica y Energética:** Cruza la densidad estimada de microplásticos por sector con el consumo real ajustado por corriente marina (nudos), capacidad útil de batería (kWh) y carga máxima de tolva (kg).
* **Comparativa Ejecutiva Antes vs. Ahora:** Contrasta en tiempo real el rendimiento de una ruta lineal secuencial tradicional frente a la selección combinatoria óptima generada por **QAOA (6 cúbits)**, calculando kilos extra recogidos, rendimiento (`kg/kWh`) y ahorro operativo anual estimado.
* **Telemetría Personalizable:** Permite cargar archivos propios en formato **CSV o Excel** con sectores, coordenadas y consumos reales de cualquier autoridad portuaria o empresa de servicios marítimos.

## 🔬 Transparencia y Adaptabilidad
Motor ejecutado sobre simulador cuántico **IBM Qiskit (`StatevectorSampler` + `QAOA`)** con formulación **QUBO** y refinamiento híbrido. Tanto las variables de entrada como los modelos hidrodinámicos son 100 % adaptables a medida según los protocolos reales de cada flota.

## 📩 Contacto y Colaboración Técnica
* **Autora:** Cindy De Mota (`nhemesysgonzalez@gmail.com`)
* **Sugerencias y Personalización:** [Abrir consulta en Issues](../../issues)

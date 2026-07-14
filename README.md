# README.txt

# Práctica: Mi Bóveda y Contenedor Seguro Fundamental

## Objetivo

Implementar un entorno seguro para la gestión de credenciales y la protección de información sensible mediante el uso de un gestor de contraseñas y un contenedor cifrado. Esta práctica permitió aplicar los conceptos de autenticación, gestión de identidad y cifrado de datos vistos en el módulo.

---

# Herramientas utilizadas

- Sistema Operativo: Kali Linux
- Gestor de contraseñas: KeePassXC
- Herramienta de cifrado: VeraCrypt

---

# Desarrollo de la práctica

## 1. Configuración del gestor de contraseñas

Se creó una base de datos segura utilizando KeePassXC protegida mediante una contraseña maestra (passphrase).

Posteriormente se agregaron tres credenciales de ejemplo utilizando el generador automático de contraseñas de KeePassXC, configurando contraseñas robustas con una longitud superior a 16 caracteres, incluyendo letras mayúsculas, minúsculas, números y símbolos.

Las cuentas creadas fueron:

- Gmail
- GitHub
- Banco Demo

Como medida adicional de seguridad, se configuró un **Key File (Archivo Llave)**, el cual debe utilizarse junto con la contraseña maestra para acceder a la base de datos.

---

## 2. Creación del contenedor cifrado

Se creó un contenedor cifrado utilizando VeraCrypt mediante las siguientes características:

- Tipo de volumen: Contenedor cifrado estándar.
- Tamaño: 100 MB.
- Algoritmo de cifrado: AES.
- Algoritmo Hash: SHA-512.
- Sistema de archivos: FAT.

Durante el proceso de creación se generó entropía moviendo el cursor del mouse antes de realizar el formateo del volumen.

---

## 3. Uso del contenedor

El contenedor fue montado correctamente mediante VeraCrypt.

Dentro del volumen cifrado se creó el archivo **aprendizajes.txt**, donde se registraron los principales conocimientos adquiridos durante el desarrollo de la práctica.

Finalmente, el volumen fue desmontado correctamente para asegurar que la información permaneciera protegida mediante cifrado.

---

# Aprendizajes obtenidos

Durante esta práctica se aprendió que:

1. Un gestor de contraseñas permite almacenar credenciales de forma segura utilizando contraseñas únicas y complejas para cada servicio.

2. El uso de un **Key File** añade una capa adicional de protección, ya que para acceder a la base de datos se requiere tanto la contraseña maestra como el archivo llave.

3. VeraCrypt permite proteger información sensible mediante contenedores cifrados, garantizando que los archivos permanezcan inaccesibles sin la contraseña correspondiente.

---

# Evidencias

Las evidencias entregadas corresponden a:

- Captura de la bóveda de KeePassXC mostrando las cuentas creadas 
- Captura del panel de seguridad donde se observa el **Key File** configurado.
- Captura de VeraCrypt mostrando el volumen cifrado montado.
- Archivo **aprendizajes.txt** almacenado dentro del contenedor cifrado.
<img width="892" height="607" alt="image" src="https://github.com/user-attachments/assets/ce3cbbf5-db41-4b29-93b9-7c95da572b3b" />
<img width="930" height="707" alt="image" src="https://github.com/user-attachments/assets/b31bceaa-8599-46a8-bdc2-bbce69100bfb" />
<img width="947" height="843" alt="image" src="https://github.com/user-attachments/assets/851a1c79-af81-4706-8acb-304f6555639b" />
<img width="962" height="778" alt="image" src="https://github.com/user-attachments/assets/a2bc9ed7-0309-4cf7-a6dc-8677d6c849eb" />




---

# Conclusión

La práctica permitió comprender la importancia de combinar mecanismos de autenticación fuerte con técnicas de cifrado para proteger la identidad digital y la información sensible. El uso de KeePassXC facilita la administración segura de credenciales, mientras que VeraCrypt proporciona una solución eficaz para proteger archivos mediante cifrado, reduciendo significativamente el riesgo de acceso no autorizado.

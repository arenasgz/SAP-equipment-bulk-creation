# Automatización de Alta Masiva de Equipos en SAP (IE01)

Script en Python para crear nuevos registros maestros de equipos de forma masiva en SAP GUI utilizando la transacción `IE01`, leyendo la información desde un archivo de Excel y configurando automáticamente datos generales, emplazamiento, organización, interlocutores, estatus de usuario y clasificación.

---

## Requisitos previos

* **Sistema operativo:** Windows (requerido para la interfaz COM `win32com`).
* **Python:** Versión 3.8 o superior instalada y agregada al `PATH`.
* **SAP GUI:** Cliente de escritorio instalado, con una sesión abierta e iniciada en la pantalla inicial de la transacción `IE01` antes de ejecutar el script.
* **SAP GUI Scripting:** Habilitado tanto en el servidor SAP (`sapgui/user_scripting = TRUE`) como en la configuración local del cliente SAP GUI (*Opciones > Accesibilidad y scripting > Scripting > Activar scripting*).

---

## Instalación paso a paso

1.Clona o descarga este repositorio en tu equipo:
   ```bash
   git clone [https://github.com/tu-usuario/tu-repositorio.git](https://github.com/tu-usuario/tu-repositorio.git)
   cd tu-repositorio

2.Instala las dependencias necesarias:
pip install -r requirements.txt
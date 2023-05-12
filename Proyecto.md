Diagrama de flujo: [AV1.CJ.pdf](https://github.com/priscillanaveda/evidenciaFinal/files/11466398/AV1.CJ.pdf)

Clases:

1. User
- Propósito: Representa un usuario del sistema de citas médicas.
- Variables:
  - `username` (String): nombre de usuario.
  - `password` (String): contraseña del usuario.
- Métodos:
  - `getUsername()`: retorna el nombre de usuario.
  - `getPassword()`: retorna la contraseña del usuario.

2. Doctor
- Propósito: Representa un médico.
- Variables:
  - `id` (int): ID del médico.
  - `name` (String): nombre del médico.
- Métodos:
  - `getId()`: retorna el ID del médico.
  - `getName()`: retorna el nombre del médico.

3. Patient
- Propósito: Representa un paciente.
- Variables:
  - `id` (int): ID del paciente.
  - `name` (String): nombre del paciente.
- Métodos:
  - `getId()`: retorna el ID del paciente.
  - `getName()`: retorna el nombre del paciente.

4. Appointment
- Propósito: Representa una cita médica.
- Variables:
  - `id` (int): ID de la cita.
  - `date` (String): fecha de la cita en formato dd/mm/aaaa.
  - `time` (String): hora de la cita en formato hh:mm.
  - `doctor` (Doctor): médico asignado a la cita.
  - `patient` (Patient): paciente asignado a la cita.
  - `amount` (double): monto de la cita.
- Métodos:
  - `getId()`: retorna el ID de la cita.
  - `getDate()`: retorna la fecha de la cita.
  - `getTime()`: retorna la hora de la cita.
  - `getDoctor()`: retorna el médico asignado a la cita.
  - `getPatient()`: retorna el paciente asignado a la cita.
  - `getAmount()`: retorna el monto de la cita.

**Descripción general de la aplicación:**
La aplicación es un sistema de citas médicas que permite registrar médicos, pacientes y citas, y generar reportes de citas y recaudación. El usuario debe ingresar su nombre de usuario y contraseña para acceder al sistema. Se presentan diferentes opciones para registrar médicos, pacientes y citas, y para ver citas programadas y generar reportes.

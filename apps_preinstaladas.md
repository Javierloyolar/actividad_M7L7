
# actividad_M7L7

# Aplicaciones Preinstaladas en Django

## 1. ¿Qué son las aplicaciones preinstaladas?

Las aplicaciones preinstaladas en Django son módulos que vienen incluidos por defecto cuando se crea un nuevo proyecto. Estas aplicaciones proporcionan funcionalidades listas para usar, como autenticación de usuarios, administración, manejo de sesiones, entre otras.

### ¿Dónde se declaran?

Se declaran en el archivo `settings.py`, dentro de la lista `INSTALLED_APPS`. Al estar incluidas ahí, Django las activa automáticamente dentro del proyecto.

### INSTALLED_APPS

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

### Explicación de cada aplicación

* **django.contrib.admin**
  Proporciona una interfaz administrativa lista para usar, donde se pueden gestionar modelos y datos desde el navegador.

* **django.contrib.auth**
  Maneja la autenticación de usuarios, incluyendo login, logout, permisos y grupos.

* **django.contrib.contenttypes**
  Permite manejar relaciones genéricas entre modelos. Es utilizada internamente por otras aplicaciones como auth.

* **django.contrib.sessions**
  Permite almacenar información de sesión para cada usuario (por ejemplo, mantener la sesión iniciada).

* **django.contrib.messages**
  Sistema para mostrar mensajes temporales al usuario (ej: “Login exitoso”).

* **django.contrib.staticfiles**
  Facilita la gestión de archivos estáticos como CSS, JavaScript e imágenes.

---

## 2. Interacción con modelos preinstalados

### Acceso al shell

```bash
python manage.py shell
```

### Crear un usuario

```python
from django.contrib.auth.models import User

user = User.objects.create_user(
    username='testuser',
    password='123456'
)
```

**Observación:**
Se crea un usuario básico con username y password. La contraseña se guarda encriptada.

---

### Asignar usuario a un grupo

```python
from django.contrib.auth.models import Group

group = Group.objects.create(name='TestGroup')
user.groups.add(group)
```

**Observación:**
El usuario queda asociado al grupo, lo que permite asignar permisos de forma más sencilla.

---

### Consultar sesiones activas

```python
from django.contrib.sessions.models import Session

Session.objects.all()
```

**Observación:**
Se listan las sesiones activas almacenadas en la base de datos. Cada sesión representa un usuario conectado o una interacción activa.

---

## 3. Acceso desde el Admin

### Habilitar el admin

Verificar que en `urls.py` esté incluido:

```python
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
]
```

### Crear superusuario

```bash
python manage.py createsuperuser
```

Luego acceder a:

```
http://localhost:8000/admin
```

**Observación:**
Desde el panel de administración se pueden ver y gestionar modelos como:

* Usuarios
* Grupos
* Sesiones

(Agregar aquí captura de pantalla opcional)

---

## 4. Reflexión final

### ¿Cuál es la aplicación más importante?

Considero que **django.contrib.auth** es la más importante, ya que casi cualquier aplicación real necesita manejar usuarios, autenticación y permisos. Sin este sistema, habría que implementar toda esa lógica desde cero.

---

### ¿Qué me llamó la atención del admin?

Me llamó la atención lo completo que es el panel de administración de Django. Sin necesidad de programar interfaces adicionales, ya se puede gestionar toda la base de datos de forma visual. Esto acelera mucho el desarrollo y facilita la administración del sistema.

---





---------------------------------------------------------------------------------------------------

Captura de creación de usuario mediante la shell:

![alt text](image.png)

Captura de creación de grupo mediante la shell:
![alt text](image-1.png)

Captura de pantalla de admin de django:
![alt text](image-2.png)
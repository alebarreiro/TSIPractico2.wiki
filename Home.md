# Casos de Uso

Seguramente tengamos poco tiempo, pero no creo sea difícil implementar los ejercicios que faltan.
Los casos de usos se pueden definir de la siguiente forma:
1. Login: Ya está, aunque lo correcto sería que websecurity utilice nuestra base para validar los campos de usuario y contraseña.
2. First Login: Este se desprende de la letra de forma oscura, ya que aparentemente la aplicación permite la creación de usuarios sin especificar un rol de administrador. Por tanto se dejará crear el usuario desde la página principal, pero en el primer login se deberá establecer una contraseña de acceso, de esta forma el usuario estará habilitado para el chat.
3. Logout, implementado.

Los demás casos de uso se desprenden directamente del práctico 1, para ello creo que se debería utilizar la REST api. Incluso para el login, es decir la lógica estaría totalmente en REST api según lo que entiendo, los controladores de WebPresentationLayer invocarán a los servicios REST.

Posiblemente se continúe con la entrada, mientras tanto trataré de resolver la migración de la base de datos para el tema del login. Se tendría que ir haciendo la implementación de los servicios REST, y posteriormente invocarlos usando AJAX.  

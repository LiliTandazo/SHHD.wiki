Para conectar con el MobaXterm
1. Vemos la direccion ip de CentOS para conectar a MobaXterm
- Código: ipconfig
2. En MobaXterm iniciamos una sesion en SSH
- En Remote Host ponemos la dirección ip de nuestro centos.
- Damos click en Specify username y ponemos nuestro usuario de centos.
- Ponemos OK y listo
3. Al conectarse me pide la contraseña tengo que poner la de centos
4. Para cambiar el puerto 22 debemos entra en superusuario
- Codigo: su -
5. Entramos al archivo que cambia en puerto.
- Código: nano /etc/ssh/shhd_config
6. Dentro del archivo vamos a la parte donde dice #Port 22 y lo cambiamos
- Nuevo Puerto: 3022
7. Guardamos con Ctrl+O, pulsamos Enter y salimos con Ctrl+X.
8. Validamos la configuración si no hay errores abrimos el puerto firewall.
- Código: sshd -t
9. Firewall
- Código: firewall-cmd --permanent --add-port=3022/tcp
success
- Código: firewall-cmd --reload
success
10. Finalmente reiniciamos el SSH.
- Código: systemctl restart sshd
11. Cerramos la sesion en MobaXterm
- Código: exit
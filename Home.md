# Correr jupyter-notebook por conexión remota:

1. Primero se debe hacer un port-foward `ssh  <user>@ssh2.inf.utfsm.cl   -L  8888:localhost:8889`, se debe tener en cuenta que debemos usar el mismo computador para el proceso, dado que si se corre un screen solo quedará en el tarro.
2. Ya logeados en el computador remoto, procedemos a activar el screen con `screen`.
3. Luego activamos el entorno virtual`source <directorio_entorno_venv>/bin/activate`.
4. Ahora corremos el notebook, y especificamos el puerto necesario `jupyter-notebook --no-browser --port=8889 --NotebookApp.password=''`.
5. Ahora basta con usar la url que nos indica la terminal, cambiando el puerto al indicado. 
6. Ahora podemos salir del screen con CTRL+SHIFT+D. 


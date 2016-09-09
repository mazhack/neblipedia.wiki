# Pasos para construir la neblipedia

1. tener instalado java 8
2. descargar el zip con los binarios de la neblipedia
3. descomprimir el zip
4. ingresar a la carpeta que se crea al descomprimir la neblipedia
5. crear un directorio con el nombre wikis
6. copiar al directorio wikis los xmldumps descargados desde la pagina de la fundacion wikipedia
7. convertir el xml en base de datos: 
   ``` # java -cp neblipedia-0.10.0.jar com.github.neblipedia.generator.XmlReader ```
8. si desea puede construir el indice: 
   ``` # java -cp neblipedia-0.10.0.jar com.github.neblipedia.lucene.Writer ```
9. ejecutar la neblipedia:
   ``` # java -jar neblipedia-0.10.0.jar ```
10. abrir el navegador en la direccion: http://127.0.0.1:8080
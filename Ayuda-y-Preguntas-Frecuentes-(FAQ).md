# No están pasando las pruebas y el log de GitHub no me dice suficiente para resolver el problema

Puedes descargar todos los artefactos (incluyendo los logs completos) desde la página de resultados de la acción.

![image](https://user-images.githubusercontent.com/468211/177217322-36a928d3-694e-4fc4-b26e-25486f107996.png)

Por favor también abre un issue en este repositorio (o haz un pull request!) si encontraste un nuevo error
que no estemos imprimiendo amigablemente desde los logs de GitHub.

# Mi "invalid-case" está dando VE

Eso quiere decir que o tu validador tuvo un error de ejecución mientras evaluaba el caso de prueba, o que no
imprimió en `stderr` el error esperado por `.expected-output`.
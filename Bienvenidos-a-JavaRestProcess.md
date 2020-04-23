El proyecto de JavaRestProcess se desarrollo con la intención de crear una API FullREST para la publicacion de servicio basado en los metodos del motor de procesos PROCESS, herramienta creada en VB, copilada en DLL y ejecutada como herramientas COM+.

La arquitectura que se aplico para el desarrollo de los servicios fue la de crear un puente de comunicacion entre java y las herramientas COM+ mediente el componente [com4j](https://com4j.kohsuke.org/). Este componente permite que java pueda instanciar metodos del COM+ desde una clase generada por dicha libreria.

Ya teniendo claro como instanciar los metodos del COM+ desde java se procedio a crear un proyecto en [Spring](https://spring.io/projects/spring-framework) para la publicacion de los servicios web mediante la API [JAX-RS](https://eclipse-ee4j.github.io/jersey/) que funciona bajo el framework Jersey.

La publicacion del proyecto se hacer mediente el Bus empresarial de [MULE](https://docs.mulesoft.com/release-notes/mule-runtime/mule-esb-3.7.0-release-notes) Version 3.7

A continuación veras informacion del desarrollo del proyecto
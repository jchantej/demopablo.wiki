# Patron Strategy (Estrategia)
## Definición
>_Patrón que define un colección de algoritmos, a los cuales encapsula y los hace intercambiables. Permitiendo de esta manera que el algoritmo pueda variar independientemente de los clientes que lo utilicen, tomado de [Helm, Johnson and Vlissides]_
## Cuando aplicar el patron Strategy?
1. Existan muchas clases relacionadas pero estas difieren solo en su comportamiento.
2. Se necesitan aplicar diferntes procesos o algoritmos a un determindo comportamiento.
3. Una clase define compartamientos con muchas sentencias condicionales (IF/ELSE SWITCH).

## Estructura
Se identifican 3 componentes:  
* Contexto
* Estrategia
* Estrategias Concretas

## Caso Práctico
> Partiendo de la idea en la cual existen muchos tipos de archivos (Audio, Video, Imagen, Texto, etc), y estos necesitan un trato especial a la hora de ser compresos, es decir que se necesitan algoritmos de compresión diferentes para tratar cada uno de ellos y en consecuencia de ello comprimirlos con una extension determinada (.7Zip, .ZIP, .RAR).  
> 
> Asumiendo que se realizaron mediciones y comparativas de varios programas de software decicados a la compresión de archivos, obtvieron que:
> - Los archivos de VIDEO deben usar el algoritmo .7Zip
> - Los archivos de AUDIO deben usar el algoritmo .WINRAR
> - Los archivos de IMAGEN deben usar el algoritmo  .ZIP  

## Aplicar el patron Strategy:
**1.** Se deben identificar los tres componentes del patron (Contexto, Estrategia y Estrategias Concretas), del problema en cuestión, en este caso se han encontrado los siguiente relaciones:
> - Contexto: **__Archivos__** a comprimir.
> - Estrategia:  Encargado de mostrar un interfaz comun para realizar el proceso de compresion, se la a definido como **__CompresionArchivo__**.
> - Estrategias Concretas: Los Archivos que van a aplicar un algoritmo determinado de acuardo a su tipo AUDIO, VIDEO, IMAGEN, etnonces se tiene: **__CompresionVideo__**, **__CompresionAudio__**, y **__CompresionImagen__**. En la imagen a continiacion se puede apreciar el diagrama:


IMAGEN

**2.** Implementación.
- Construir la interfaz comun (Estrategia), que en este caso sera un clase abstracta, que con un atributo _nombre_, los metodos _getNombre_ y un metodo abstracto _comprimirArchivo_ que devuelve un String.  
~~~
public  abstract class  CompresionArchivo  {  
    private String nombreArchivo;  
    public CompresionArchivo(String nombreArchivo) {  
       super();  
       this.nombreArchivo = nombreArchivo;  
    }  
    public String getNombreArchivo() {  
        return nombreArchivo;  
    }  
    public abstract String comprimirArchivo();  
}
~~~
***
- Construir las estrategias concretas, las mismas que deben heredar de _**CompresionArchivo**_.  
Estrategia concreta **_CompresionVideo_**
~~~
public class CompresionVideo extends CompresionArchivo {
    public CompresionVideo(String nombreArchivo) {
        super(nombreArchivo);
    }
    @Override
    public String comprimirArchivo() {
        return super.getNombreArchivo()+".7Zip";
    }
}
~~~
***
Estrategia concreta **_CompresionAudio_**
~~~
public class CompresionAudio extends CompresionArchivo{
    public CompresionAudio(String nombreArchivo) {
        super(nombreArchivo);
    }
    @Override
    public String comprimirArchivo() {
        return  super.getNombreArchivo()+".WinRar";
    }
}
~~~

***
Estrategia concreta **_CompresionImagen_**
~~~
public class CompresionImagen extends CompresionArchivo{
    public CompresionAudio(String nombreArchivo) {
        super(nombreArchivo);
    }
    @Override
    public String comprimirArchivo() {
        return  super.getNombreArchivo()+".Zip";
    }
}
~~~
***
Estrategia concreta **_CompresionNoSoportada_**  
Por lo general se recomienda implementar un estrategia concreta que no se puede cotemplar dentro del dominio para algun problema en particulara, para el caso en cuestion, se crea la estrategia concreta **_CompresionNoSoportada_**, dado el caso que requieran una compresion para tipo de archivo inexitente, o la compresion para ese tipo de archivo no este soportada aun.
~~~
public class CompresionNoSoportada extends CompresionArchivo {
    public CompresionNoSoportada(String nombreArchivo) {
        super(nombreArchivo);
    }
    @Override
    public String comprimirArchivo() {
        return "NO SOPORTADA";
    }
}
~~~
***
- Construir el contexto que este caso sera la clase Archivo, la cual mediante agregación hace referencia a la estrategia(Clase abstracta CompresionArchivo). En este caso es el constructor es quien le llega un tipo de compresion especifca por medio de la interfaz (clase abstracta), es decir ahi se construira un objeto de una estrategia concreta, y la enviara a comprimir dependiendo del objeto que le llegue (Video, Audio, Imagen, o no soportado)
Contexto **_Archivo_**
~~~
public class Archivo {
    private CompresionArchivo compresionArchivo;
    public Archivo(CompresionArchivo compresionArchivo) {
        super();
        this.compresionArchivo = compresionArchivo;
    }
    public String comprimirArchivo() {  
        return compresionArchivo.comprimirArchivo();
    }
}
~~~

**2.** Pruebas.











 







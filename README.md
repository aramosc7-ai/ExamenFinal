# ExamenFinalKotlin
 1.- Se corrigió usando var porque la variable cambia de valor. Se agregó println para mostrar el resultado.

  fun main() {
    var edad = 20
    edad = 25
    println(edad)
}

<img width="210" height="79" alt="image" src="https://github.com/user-attachments/assets/d0ff2526-6343-4f8e-b78d-4aa154bd55d3" />

2.- Se corrigió usando == para comparar valores, ya que = es solo para asignar.

 fun main() {
    val x = 10
    if (x == 10) {
        println("Correcto")
    }
}

<img width="216" height="88" alt="image" src="https://github.com/user-attachments/assets/484dfffd-bc5d-4ea1-ba88-dd32c9a14b52" />

3.- Se inicializó la variable nombre porque en Kotlin no se pueden usar variables sin valor.

 fun main() {
    val nombre: String = "Alessandra"
    println(nombre)
}

<img width="203" height="78" alt="image" src="https://github.com/user-attachments/assets/a4e04032-e02f-4e70-896d-745388b55473" />

4.- Se usa when con condiciones para evaluar si la nota aprueba o no.

 fun main() {
    val nota = 15
    when {
        nota >= 11 -> println("Aprobado")
        else -> println("Desaprobado")
    }
}

<img width="178" height="75" alt="image" src="https://github.com/user-attachments/assets/2972d80c-0668-45da-a1e8-7c975de43b53" />

5.- El for recorre números del 1 al 5 usando la forma correcta de Kotlin.

 fun main() {
    for (i in 1..5) {
        println(i)
    }
}

<img width="108" height="182" alt="image" src="https://github.com/user-attachments/assets/dddfbd12-ff72-4329-b7a7-5f3db16f3ed2" />

6.- Se usó correctamente if-else para evaluar si el número es mayor o menor.

 fun main() {
    val numero = 5
    if (numero > 10) {
        println("Mayor")
    } else {
        println("Menor")
    }
}

<img width="135" height="71" alt="image" src="https://github.com/user-attachments/assets/a4b628f3-aec2-4b43-89cd-5c1ba9e843ae" />

7.- Se corrigió el when usando condiciones por rangos para clasificar la nota.

 fun main() {
    val nota = 18
    when {
        nota >= 18 -> println("Excelente")
        nota >= 11 -> println("Aprobado")
        else -> println("Desaprobado")
    }
}

<img width="168" height="61" alt="image" src="https://github.com/user-attachments/assets/2477e0aa-5a4e-44a2-bf8c-40ac3420f45e" />

8.- Se agregó main() para poder ejecutar la función saludo().

fun saludo(): String {
    return "Hola"
}

fun main() {
    println(saludo())
}

<img width="99" height="52" alt="image" src="https://github.com/user-attachments/assets/53aa049f-9dc2-4568-a975-eed308213387" />

9.-  Se corrigió llamando a la función mostrar con un parámetro (nombre).

fun mostrar(nombre: String) {
    println(nombre)
}

fun main() {
    mostrar("Alessandra")
}

<img width="186" height="53" alt="image" src="https://github.com/user-attachments/assets/183e49f6-4ced-484a-8ce6-0196af685a1e" />

10.- Se corrigió eliminando la duplicación de la variable y usando println para mostrar el valor.

 fun main() {
    var x = 10
    x = 20
    println(x)
}

<img width="109" height="75" alt="image" src="https://github.com/user-attachments/assets/7ae6e4fa-f2b9-4dda-aa9a-42b710d6e25d" />

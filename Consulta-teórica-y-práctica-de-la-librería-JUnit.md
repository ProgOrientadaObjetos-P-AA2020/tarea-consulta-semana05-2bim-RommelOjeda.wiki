### -¿Qué es y para que sirve JUnit?
JUnit es un conjunto de clases que **permite realizar la ejecución de clases Java de manera controlada**, 
para poder evaluar si el funcionamiento de cada uno de los métodos de la clase se comporta como se espera.
Es decir, en función de algún valor de entrada se evalúa el valor de retorno esperado; si la clase cumple con la 
especificación, entonces JUnit devolverá que el método de la clase pasó exitosamente la prueba; en caso de 
que el valor esperado sea diferente al que regresó el método durante la ejecución, JUnit devolverá un fallo en el método correspondiente.

**paquetes a utilizar:** "import junit.framework.TestCase;"---"import org.junit.Test;"  

### -Aserciones del Paquete:

**assertTrue(expresión):** comprueba que expresión evalúe a true 

**assertFalse(expresión):** comprueba que expresión evalúe a false 

**assertEquals(esperado,real):** comprueba que esperado sea igual a real 

**assertNull(objeto):** comprueba que objeto sea null 

**assertNotNull(objeto):** comprueba que objeto no sea null 

**assertSame(objeto_esperado,objeto_real):** comprueba que objeto esperado y objeto real sean el mismo objeto 

**assertNotSame(objeto_esperado,objeto_real):** comprueba que objeto esperado no sea el mismo objeto que objeto real 

**fail():** hace que el test termine con fallo

**Ejemplo 1:**

public class MyTest {

    @Test
    public void onePlusOneShouldBeTwo() {
        int sum = 1 + 1;
        assertEquals(2, sum);  //Comprueba que el resultado sea el esperado
    }
}

**Ejemplo 2:**

public class PruebaJunit {

    @Test
    public void PruebaJunit AppendShouldConcatinate()  {
        StringBuilder stringBuilder = new StringBuilder();
        stringBuilder.append("Rommel");
        stringBuilder.append("Alexander");
        stringBuilder.append("Ojeda");

        assertEquals("RommelAlexanderOjeda", stringBuilder.toString());
    }

}

JUnit es también un medio de controlar las pruebas de regresión, necesarias cuando una parte del código ha sido modificado y se desea ver que el nuevo código cumple con los requerimientos anteriores y que no se ha alterado su funcionalidad después de la nueva modificación.
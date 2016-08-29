
### 3. Overload constructors and methods

### 4. Use the instanceof operator and casting



### 5. Use virtual method invocation

### 6. Override the hashCode, equals, and toString methods from the Object class to improve the functionality of your class.

Assumindo que o contrato do <code>equals</code> e do <code>hashCode</code> estão sendo cumpridos.<br/>
Podemos dizer que: 
* Dois objetos com <code>hashCode</code> iguais podem ser diferentes;
* Dois objetos com <code>hashCode</code> diferentes, realmente são diferentes;

Se o método <code>equals()</code> retornar verdadeiro o método <code>hashCode()</code> para ambos os objetos deve retornar o mesmo valor. O inverso não é obrigatório.


### 7. Use package and import statements
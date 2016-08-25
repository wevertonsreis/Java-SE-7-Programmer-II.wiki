
### 3. Overload constructors and methods

### 4. Use the instanceof operator and casting

Exemplo:
```
interface I{}
class A implements I{}
class B extends A {}
class C extends B{}

A a = new A();
B b = new B(); 
```
<code>b</code> é um A então o cast é permitido;<br>
<code>b</code> não implementa I, mas ele herda de A que implementa I
```
a = (B)(I)b; //VAI COMPILAR E EXECUTAR COM SUCESSO
```
<code>a</code> implementa I, então cast correto;<br>
O cast explicito para B é valido, entretando esse a não esta apontando para um objeto do tipo <code>b</code> sendo assim vai dar erro em tempo de execução.
```
b = (B)(I) a //VAI COMPILAR MAS VAI DAR ERRO EM TEMPO DE EXECUCAO
```

No exemplo abaixo tudo vai retornar <code>true</code>:
```
class A {}
class B extends A {}
class C extends B {}
class D extends C {}

public class Teste5 {

	public static void main(String[] args) {
		D d = new D();

		System.out.println("d instanceof A? " + (d instanceof A));
		System.out.println("d instanceof B? " + (d instanceof B));
		System.out.println("d instanceof C? " + (d instanceof C));
		System.out.println("d instanceof D? " + (d instanceof D));	
	}
}
```


### 5. Use virtual method invocation

### 6. Override the hashCode, equals, and toString methods from the Object class to improve the functionality of your class.

Assumindo que o contrato do <code>equals</code> e do <code>hashCode</code> estão sendo cumpridos.<br/>
Podemos dizer que: 
* Dois objetos com <code>hashCode</code> iguais podem ser diferentes;
* Dois objetos com <code>hashCode</code> diferentes, realmente são diferentes;

Se o método <code>equals()</code> retornar verdadeiro o método <code>hashCode()</code> para ambos os objetos deve retornar o mesmo valor. O inverso não é obrigatório.


### 7. Use package and import statements
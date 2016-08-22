### 1. Use access modifiers: private, protected, and public

Quando o programador não define um construtor, o compilador insere um automaticamente com o mesmo modificador de acesso que a classe possui.

***

O código abaixo é valido, lembrando que o modificador de acesso <code>private</code> leva em consideração a classe e não o objeto.
```
class A {
  private int i;
  
  public void modifyOther(A a1) {
	  a1.i = 20;
  }
}
```

### 2. Override methods

Em um método override a exceção pode ser:
* Igual;
* Filha;
* RuntimeException;
* Nenhuma.

***

Nesse cenário uma possível implementação seria utilizar uma exceção filha, para que compile corretamente.
```
interface I1 {
	void m1() throws java.io.IOException;
} 

interface I2 {
	void m1() throws java.io.FileNotFoundException;
}

public class Teste2 implements I1, I2 {
	@Override
	public void m1() throws FileNotFoundException {
	}
}
```

***

Não pode lançar uma exceção verificada.
Ele pode lançar qualquer exceção não verificada.
Ele pode não lançar nada.
```
class TaskBase {
	int getStatusCode(Object obj) throws NullPointerException {
		if(obj != null ) return 1;
		else return 0;
	} 
} 

class ParallelTask extends TaskBase {    
	//override getStatusCode method.
}

```

Nesse cenario para realizar o override corretamente os dois métodos devem ser atendidos.<br>
Para isso devemos ou deixar sem lançar exceção ou lançar uma exceção não verificada.
```
interface I1{
	void m1() throws IOException;
}

interface I2{
	void m1() throws SQLException;
}
```
Opção 1:
```
public class Teste3 implements I1, I2 {
	@Override
	public void m1() throws RuntimeException {}
}
```
Opção 2:
```
public class Teste3 implements I1, I2 {
	@Override
	public void m1() {}
}
```
O código abaixo é invalido, lembrando que o modificador de acesso não pode ser menos restritivo ao realizar o override.
```
abstract class Saloon {
   protected int m1(){ return 0; }
}

public class OverridingSaloon extends Saloon{
   int m1(){ return 1; }
}
```

***

O código abaixo não compila. Os métodos apresentam ambiguidade.
```
class Point { int x, y; }
class ColoredPoint extends Point { int color; }
class Test{
	static void test(ColoredPoint p, Point q){
		System.out.println("(ColoredPoint, Point)");
	}
	static void test(Point p, ColoredPoint q){
		System.out.println("(Point, ColoredPoint)");
	}
	public static void main(String[] args){
		ColoredPoint cp = new ColoredPoint();
		test(cp, cp);
	}
}
```

***

O resultado da execução desse código é: <code>going, gone</code>
```
class Teste6 {

   public static void main(String[] args){
      String s = "going";
      print(s,  s = "gone");
   }
   
   static void print(String a, String b){
      System.out.println(a +", "+ b );
   }
   
}
```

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
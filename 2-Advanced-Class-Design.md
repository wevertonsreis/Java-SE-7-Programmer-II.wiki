### 4. Create top-level and nested classes

O código abaixo não compila, no método <code>public void doA() { inner1.doA(); }</code> o método apresentado na classe anônima não é acessível.<br>
Lembre também que na criação da classe anônima é necessário finalizar com <code>;</code>
```
public class TopClass {
   public Inner inner1 = new Inner(){
       public void doA(){  System.out.println("doing A"); }
   };
   public void doA() { inner1.doA(); }
}

class Inner {
   int value;
}

```

***

Instanciando _inner class_:
```
public class TestClass{
   public class A{}
   public static class B {}

   public static void main(String args[]){
      class C{}
   }
}
```
Opção valida:
```
new TestClass().new A();
```
A classe B é _static inner class_ e não pode ser instanciada dessa maneira:
```
new TestClass().new B();
```
Maneira correta:
```
new TestClass.B()
```

***

Uma _static inner class_ pode ter membros não _static_.
```
class TopClass {
	static class Inner {	
		private String nome;	
	}
}
```

***

Lembretes:
* Uma _inner class_ pode ser privada;
* Uma _inner class_ pode herdar da _outer class_;
* Para acessar um atributo da _outer class_: <code>Onion.this.data</code>
```
public class Onion {
	private String data = "skin";

	private class Layer extends Onion {
		String data = "thegoodpart";

		public String getData() {
			return data;
		}
		public String getDataDoOnion() {
			return Onion.this.data;
		}
	}

	public String getData() {
		return new Layer().getData();
	}
	
	public String getDataDoOnion() {
		return new Layer().getDataDoOnion();
	}

	public static void main(String[] args) {
		Onion o = new Onion();
		System.out.println(o.getData());        // thegoodpart
		System.out.println(o.getDataDoOnion()); // skin
	}
}
```

***

Lembretes:
```
public class Teste2 {

	private String strPrivada = "private";
	protected String strProtegida = "protected";;
	String strPadrao = "default";
	public String strPublica = "public";;
	
	// inner class
	public class Inner{
		
		private void teste() {
			// Independente do modificador de acesso, os membros pode ser utilizado na inner class
			
			System.out.println(strPrivada);
			System.out.println(strProtegida);
			System.out.println(strPadrao);
			System.out.println(strPublica);
			
			System.out.println(Teste2.this.strPrivada);
			System.out.println(Teste2.this.strProtegida);
			System.out.println(Teste2.this.strPadrao);
			System.out.println(Teste2.this.strPublica);
		}
		
	}
	
	// static inner class
	public static class InnerStatic{
		
		private void teste() {
			// Os membros da outer class nao são static então nao compila
			
//			System.out.println(strPrivada);
//			System.out.println(strProtegida);
//			System.out.println(strPadrao);
//			System.out.println(strPublica);
//			
//			System.out.println(Teste2.this.strPrivada);
//			System.out.println(Teste2.this.strProtegida);
//			System.out.println(Teste2.this.strPadrao);
//			System.out.println(Teste2.this.strPublica);
			System.out.println("Teste");
		}
		
	}
	
	public static void main(String[] args) {
		//Para funcionar deve existir uma instancia de Teste2
//		new Inner();
		
		new Teste2().new Inner().teste();
		
		new InnerStatic().teste();
		
		new Teste2.InnerStatic().teste();
	}
	
}
```

***

Lembre que nem sempre é possivel referencia um membro da _outer class_ na _inner class_.<br>
O exemplo abaixo é um deles: _shodowing_
````
public class Teste3 {

	private String nome = "Eu sou Outer";;
	
	class Inner extends Teste3 {
		
		private String nome = "Eu sou Inner";

		public String getNome() {
			return nome;
		}
		
		public String getNomeOuter() {
			return Teste3.this.nome;
		}
		
	}
	
	public static void main(String[] args) {
	        System.out.println(new Teste3().new Inner().nome); //Eu sou Inner
		System.out.println(new Teste3().nome); //Eu sou Outer
		System.out.println(new Teste3().new Inner().getNomeOuter()); //Eu sou Outer	
	}

}
````

***

É possivel criar instancias diferentes com a mesma _outer class_.
```
public class Teste4 {

	class Inner {}
	
	public static void main(String[] args) {
		Teste4 teste4 = new Teste4();
		
		Inner inner1 = teste4.new Inner();
		Inner inner2 = teste4.new Inner();
		
		System.out.println("Estão apontandos para o mesmo objeto = " + (inner1 == inner2)); // false
	}

}
```

***

Lembretes:
* Mesmo uma _outer class_ sendo <code>final</code> ela pode ter _inner class_;
* O _no access modifier_ <code>static</code> não pode ser utilizado em _top level class_ ou _class_ que não é membro;
* Classes declaradas dentro de metodos não podem ser <code>static</code>;

***

## 5. Use enumerated types

* Construtor para _enum_ só é permitido `private`;
* Um _enum_ herda de java.lang.Enum, sendo assim não pode herdar de outras classes;
* Um _enum_ pode implementar interfaces;
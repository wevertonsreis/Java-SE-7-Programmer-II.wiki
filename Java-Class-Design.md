### 1. Use access modifiers: private, protected, and public

### 2. Override methods

Um método override a exceção pode ser igual, filha, RuntimeException ou nenhuma.

Lembre:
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

Nesse cenario a exceção deve ser a filha, para que compile corretamente.

### 3. Overload constructors and methods

### 4. Use the instanceof operator and casting

### 5. Use virtual method invocation

### 6. Override the hashCode, equals, and toString methods from the Object class to improve the functionality of your class.

### 7. Use package and import statements
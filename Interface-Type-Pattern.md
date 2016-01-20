# Interface Type
_(implementation strategy design pattern)_

## Scope
Java 8 does not provide a clean and easy way to define custom variable types. In order to do this, developers are forced to create a class with a lot of boilerplate code. To reduce the resulting increase in duplicated code amount, some prefer to use inheritance, which limits the potential of type classes, due to the “single inheritance” restriction in the Java language.

This pattern provides a way to define custom variable types with immutable state, compile-time type-safety and minimum required code to be implemented in each type class, using Java interfaces, instead of inheritance mechanism, and class generation.

## Design
![](https://raw.githubusercontent.com/hammelion/jintertype/master/interface_type_pattern.png)
## Usage example
### Declaration

```java
public class ConcreteTypeWithStringValue implements Type<String> {
}
```
### Initialization

```java
final ConcreteTypeWithStringValue variableName = Type.of("val", ConcreteTypeWithStringValue.class);
final ConcreteTypeWithStringValue nullValue = Type.of(null, ConcreteTypeWithStringValue.class);
```

### Usage

```java
String value = variableName.value(); // value = “val”
String value = nullValue.value(); // value = null
```

### Implementation example

```java
@Immutable
public interface Type<V> {
   HashMap<Integer, Function> instantiators = new HashMap<>();
   default V value() {
  return null;
   }
default boolean isValid() {
   return true;
}
static <V, C extends Type<V>> C of(V value, Class<C> clazz) {
   if (value == null)
       try {
           return clazz.newInstance();
       } catch (InstantiationException | IllegalAccessException e) {
           return null;
       }
   Function instantiator;
   synchronized (instantiators) {
       instantiator = instantiators.get(clazz.hashCode());
       if (instantiator == null) {
           try {
               // In this example javassist is used to create new classes
               final CtClass origClassCt = ClassPool.getDefault().get(clazz.getCanonicalName());
               final String extClassName = clazz.getName() + "_Type";
               final CtClass extClassCt = ClassPool.getDefault().makeClass(extClassName, origClassCt);
               ClassPool.getDefault().importPackage(Type.class.getPackage().getName());
               try {
                   // Force override of methods. Can be implemented in softer way.
                   final CtMethod equals = CtNewMethod.make(
                           "public boolean equals(Object o) { if (this == o) return true; if (o == null || getClass() != o.getClass()) return false; Type type = (Type) o; return !(value() != null ? !value().equals(type.value()) : type.value() != null); }",
                           extClassCt);
                   extClassCt.addMethod(equals);
                   final CtMethod hashCode = CtNewMethod
                           .make("public int hashCode() { return value() != null ? value().hashCode() : 0; }", extClassCt);
                   extClassCt.addMethod(hashCode);
                   final CtMethod toString = CtNewMethod.make("public String toString() { return String.valueOf(value()); }",
                           extClassCt);
                   extClassCt.addMethod(toString);

                   CtField valueField = CtField.make("private final " + value.getClass().getSimpleName() + " value;",
                           extClassCt);
                   extClassCt.addField(valueField);
                   CtConstructor constructor = CtNewConstructor.make("protected " + clazz.getSimpleName() + "("
                           + value.getClass().getSimpleName() + " value) { this.value = value; }", extClassCt);
                   extClassCt.addConstructor(constructor);

                   final CtMethod getValue = CtNewMethod.make("public final Object value() { return this.value; }",
                           extClassCt);
                   extClassCt.addMethod(getValue);
                   extClassCt.toClass();
                   final CtClass instantiatorCt = ClassPool.getDefault().makeClass(extClassName + "_Instantiator");
                   instantiatorCt.addInterface(ClassPool.getDefault().get(Function.class.getCanonicalName()));
                   instantiatorCt.addMethod(CtNewMethod.make("public Object apply(Object t) { return new " + extClassName
                           + "((" + value.getClass().getName() + ")t); }", instantiatorCt));
                   instantiator = (Function) instantiatorCt.toClass().newInstance();
                   instantiators.put(clazz.hashCode(), instantiator);
               } catch (CannotCompileException | InstantiationException | IllegalAccessException e1) {
                   extClassCt.defrost();
                   throw e1;
               }
           } catch (NotFoundException | CannotCompileException | InstantiationException | IllegalAccessException e1) {
               instantiator = instantiators.get(clazz.hashCode());
           }
       }
   }
   C object = (C) instantiator.apply(value);
   if (object.isValid())
       return object;
   throw new ValidationException("Invalid value " + String.valueOf(value) + " for type " + clazz.getSimpleName());
}
}
```

## Equals, toString and hashCode
### Description
It is a very common issue, that a comparison of values of custom typed variables is needed. Traditionally it is implemented by overriding the equals and hashCode methods of Object class. As in java every class is inherited from Object class, there is no way to override Object’s methods in Type interface.

However it is possible to extend a particular type on the fly, using class generation.
Responsible part of code

```java
[...]
 final CtMethod equals = CtNewMethod.make(
                       "public boolean equals(Object o) { if (this == o) return true; if (o == null || getClass() != o.getClass()) return false; Type type = (Type) o; return !(value() != null ? !value().equals(type.value()) : type.value() != null); }",
                       extClassCt);
               extClassCt.addMethod(equals);
               final CtMethod hashCode = CtNewMethod
                       .make("public int hashCode() { return value() != null ? value().hashCode() : 0; }", extClassCt);
               extClassCt.addMethod(hashCode);
               final CtMethod toString = CtNewMethod.make("public String toString() { return String.valueOf(value()); }",  extClassCt);
               extClassCt.addMethod(toString);
[...]
```

### Usage in unit test example

```java
final ConcreteTypeWithStringValue var1 = Type.of("val", ConcreteTypeWithStringValue.class);
final ConcreteTypeWithStringValue var2 = Type.of("val", ConcreteTypeWithStringValue.class);
final ConcreteTypeWithStringValue var3 = Type.of("otherVal", ConcreteTypeWithStringValue.class);

assertTrue(var1.equals(var1));
assertTrue(var1.equals(var2));
assertFalse(var1.equals(var3));

assertTrue(var1.hashCode()==var1.hashCode());
assertTrue(var1.hashCode()==var2.hashCode());
assertFalse(var1.hashCode()==var3.hashCode());
```

### More advanced example
#### Declaration

```java
public class TypeWithTypeValue implements Type<ConcreteTypeWithStringValue> {
}
```

#### Unit test method

```java
final TypeWithTypeValue var1 = Type.of(Type.of("val", ConcreteTypeWithStringValue.class), TypeWithTypeValue.class);
final TypeWithTypeValue var2 = Type.of(Type.of("val", ConcreteTypeWithStringValue.class), TypeWithTypeValue.class);
final TypeWithTypeValue var3 = Type.of(Type.of("otherVal", ConcreteTypeWithStringValue.class), TypeWithTypeValue.class);

assertTrue(var1.equals(var1));
assertTrue(var1.equals(var2));
assertFalse(var1.equals(var3));

assertTrue(var1.hashCode()==var1.hashCode());
assertTrue(var1.hashCode()==var2.hashCode());
assertFalse(var1.hashCode()==var3.hashCode());
```

## Validation
### Description
It is often needed, that a particular validation rule is applied to a particular Class Type. There is a variety of possible solutions, each one with it’s own pros and cons.

Nevertheless it is very easy to extend a pattern implementation to support a clear and concern-separated validation.

### Responsible part of code

```java
[...]
default boolean isValid() {
   return true;
}
[...]
 if (object.isValid())
       return object;
   throw new ValidationException("Invalid value " + String.valueOf(value) + " for type " + clazz.getSimpleName());
[...]
```

### Declaration

```java
public class ConcreteTypeWithStringValue implements Type<String> {
@Override public boolean isValid() {
   return value() == null || value().length() < 4;
}
}
```

### Unit test method

```java
final ConcreteTypeWithStringValue var1 = Type.of("val", ConcreteTypeWithStringValue.class);
// OK

final ConcreteTypeWithStringValue var1 = Type.of("tooLongVal", ConcreteTypeWithStringValue.class); 
// IllegalArgumentException
```
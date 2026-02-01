# Kotlin 类型解析器

[English](README.md) | [简体中文](README-zh_CN.md)

用于解析 Kotlin 类型的工具，尤其是泛型类型；支持 Kotlin JVM。

## 安装

在你的 `build.gradle.kts` 中添加以下依赖：

```kts
repositories {
    maven("https://maven.pkg.github.com/chuanwise/kotlin-type-resolver")
}

dependencies {
    implementation("cn.chuanwise:kotlin-type-resolver:0.1.0")
}
```

## 快速开始

### `ResolvableType<T>`

可用于解析泛型类型，包括嵌套类和函数。

```kotlin
// 使用 `ResolvableType<T>` 解析给定类型的泛型。
val string = ResolvableType<String>()
assertFalse(string.isNullable)

// 支持可空类型。
val nullableString = ResolvableType<String?>()
assertTrue(nullableString.isNullable)

// 可空类型可以被非空类型赋值，反之不行。
assertTrue(nullableString.isAssignableFrom(string))
assertFalse(string.isAssignableFrom(nullableString))

// 从类型中提取类型参数。
// 因为 String 实现了 Comparable<String>，所以可以提取 Comparable 的类型参数。
val comparableT = string.getTypeArgumentOrFail(Comparable::class, "T").type!!
assertEquals(string, comparableT)

// 获取原始类和原始类型。
val kClass = string.rawClass
val kType = string.rawType
assertEquals(String::class, kClass)
assertEquals(typeOf<String>(), kType)

// 处理泛型类型的协变和逆变。
// 因为 List<in T>，所以 List<String> 可以赋值给 List<Any>。
val stringList = ResolvableType<List<String>>()
val anyList = ResolvableType<List<Any>>()
assertTrue(anyList.isAssignableFrom(stringList))
```

嵌套类也支持：

```kotlin
class Foo {
    inner class Bar
}

// 通过 `outerType` 获取外部类的可解析类型，如果没有外部类则返回 null。
val foo = ResolvableType<Foo>()
val fooBar = ResolvableType<Foo.Bar>()
assertEquals(fooBar, foo.outerType)
```

---

### `ResolvableFunction<T>`

可以通过 `ResolvableType<*>.memberFunctions` 获取成员函数，或者通过 `ResolvableFunction<T>(rawFunction)` 创建可解析函数。

```kotlin
class Foo1<T> {
    inner class Bar1 {
        fun baz1(t: List<T>): T = error("Not implemented")
    }
}

// 泛型类型参数可以从外部类推断。
val bar1 = ResolvableType<Foo1<String>.Bar1>()
val baz1 = bar1.memberFunctions.single { it.rawFunction.name == "baz1" }
assertEquals(ResolvableType<String>(), baz1.returnType)
assertEquals(ResolvableType<List<String>>(), baz1.parameters.last().type)

class Foo2<T> {
    class Bar2<T> {
        fun baz2(t: List<T>): T = error("Not implemented")
    }
}

// 支持同名的多个泛型参数。
val bar2 = ResolvableType<Foo2<String>.Bar2<Int>>()
val baz2 = bar2.memberFunctions.single { it.rawFunction.name == "baz2" }
assertEquals(ResolvableType<Int>(), baz2.returnType)
assertEquals(ResolvableType<List<Int>>(), baz2.parameters.last().type)

// 如果类型更复杂，比如包含多层嵌套，也能正确推断。
class Foo3<T> {
    inner class Foo3 {
        inner class Foo3<T, U> {  // 外部 foo3
            inner class Foo3 {    // 内部 foo3
                fun <G> foo(t: Map<Map<U, List<Map<T, String>>>, U>): Pair<T, Map<U, G>> = error("Not implemented")
            }
        }
    }
}

val foo3 = ResolvableType<Foo3<Float>.Foo3.Foo3<Double, String>>()
val innerFoo3 = foo3.memberTypes.single()

val fooFun = innerFoo3.memberFunctions.single { it.rawFunction.name == "foo" }
val fooFunT = fooFun.parameters.last()
assertEquals(
    ResolvableType<Map<Map<String, List<Map<Double, String>>>, String>>(),
    fooFunT.type
)

// 因为函数 foo 的泛型参数 G 无法推断，但仍然可以获取类型的其他部分。
val fooFunReturnType = fooFun.returnType    // Pair<T, Map<U, G>>，其中 G 未知
assertEquals(
    ResolvableType<Double>(),
    fooFunReturnType?.getTypeArgument<Pair<*, *>>(0)?.type
)

// 获取 Pair 的第二个泛型参数类型的结果，即 Map<U, G>，其中 U 是 String，G 未知。
assertEquals(
    ResolvableType<String>(),
    fooFunReturnType?.getTypeArgument<Pair<*, *>>(1)?.type
        ?.getTypeArgument<Map<*, *>>("K")?.type
)
```
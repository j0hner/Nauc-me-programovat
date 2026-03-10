# Metody

Jsou opakovatelně použitelné bloky kódu. Představ si, že tvůj program má nějakou složitou funkcionalitu a potřebuješ ji použít více než jednou. Asi by nebylo praktické, kdybys musel/a kopírovat tu funkcionalitu pořád a pořád dokola. Co metody umožňují, je napsat kód jednou, pojmenovat ho a potom se na něj odkazovat pouze jménem.

## Syntaxe

Příklad jednoduché sytaxe:

```java
static void Jmeno() {
    // funkcionalita
}

Jmeno() // reference
```
Když metodu definujeme kód neproběhne. To se děje až v momentě, kdy referujeme na kód uvnitř, tedy ji **voláme**. V momentě volání běh kódu přeskočí na **tělo** metody (tedy kód uvnitř), a po doběhnutí těla se běh přesune tam, kde byla metoda volána

::: tutor
```java
class Program {
    public static void main(String[] args) {
        System.out.println("calling first");
        first()
        System.out.println("calling third");
        third()
        System.out.println("calling second");
        second()
    }

    static void first() {
        System.out.println("running first");
    }

    static void second() {
        System.out.println("running third");
    }
    
    static void third() {
        System.out.println("running second");
    }
}
```
vytiskne následující:
```
calling first
running first
calling third
running third
calling second
running second
```
:::

::: tip
# Poznámka

Možná už jsis uvědomil/a, že `main`, tedy počátek programu je taky metoda. JVM ji "pod kapotou" zavolá.
:::

## Návratový typ a argumenty

Volání kódu opakovaně je sice skvělé, ale to ještě není všechno co metody umí. Pokud metoda například něco počítá, je většinou potřeba dále pracovat s hodnotou, na kterou se operací přijde. K tomuto účelu slouží výraz `return`. K anotaci toho, že má metoda něco vracet se používá parametr hned před jménem. Pokud metoda nic nevrací použijeme `void`, jinak na jeho místo dáme datový typ, který metoda vrací.

```java
class Program {
    public static void main(String[] args) {
        
    }

    static int ReturnExample() {
        int value = (123 - 12) % 7

        return value
    }
}
```
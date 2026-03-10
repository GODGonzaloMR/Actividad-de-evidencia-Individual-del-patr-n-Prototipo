# Patrones de Diseño

**Nombre:** Gonzalo Cortez Huerta

**Número de Control:** 22210761

**Profesora:** Maribel Guerrero Luis

**Fecha:** 9 de marzo de 2026

[![Chat-GPT-Image-9-mar-2026-23-54-45.png](https://i.postimg.cc/mDFvGHwZ/Chat-GPT-Image-9-mar-2026-23-54-45.png)](https://postimg.cc/N9BJ6LSZ)

## Código

```csharp
using System;

abstract class ExamenPrototype
{
    protected string claveMateria;
    protected string nombreMateria;
    protected string docente;
    protected string salon;
    protected string grupo;

    public abstract ExamenPrototype Clone();

    public void SetGrupo(string g)
    {
        grupo = g;
    }

    public void Mostrar()
    {
        Console.WriteLine("Materia: " + nombreMateria);
        Console.WriteLine("Clave: " + claveMateria);
        Console.WriteLine("Docente: " + docente);
        Console.WriteLine("Salón: " + salon);
        Console.WriteLine("Grupo: " + grupo);
        Console.WriteLine("-----------------------------");
    }
}

class PatronesPrototype : ExamenPrototype
{
    public PatronesPrototype()
    {
        claveMateria = "DSW101";
        nombreMateria = "Patrones de Diseño";
        docente = "Dr. López";
        salon = "A1";
    }

    // CLONACIÓN
    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class ProgramacionPrototype : ExamenPrototype
{
    public ProgramacionPrototype()
    {
        claveMateria = "PRG102";
        nombreMateria = "Programación";
        docente = "Ing. Martínez";
        salon = "B2";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class BaseDatosPrototype : ExamenPrototype
{
    public BaseDatosPrototype()
    {
        claveMateria = "BD103";
        nombreMateria = "Base de Datos";
        docente = "Ing. García";
        salon = "C1";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class RedesPrototype : ExamenPrototype
{
    public RedesPrototype()
    {
        claveMateria = "RED104";
        nombreMateria = "Redes";
        docente = "Ing. Hernández";
        salon = "D3";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class SOPrototype : ExamenPrototype
{
    public SOPrototype()
    {
        claveMateria = "SO105";
        nombreMateria = "Sistemas Operativos";
        docente = "Dr. Ramírez";
        salon = "A3";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class IAPrototype : ExamenPrototype
{
    public IAPrototype()
    {
        claveMateria = "IA106";
        nombreMateria = "Inteligencia Artificial";
        docente = "Dr. Torres";
        salon = "B4";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class ISPrototype : ExamenPrototype
{
    public ISPrototype()
    {
        claveMateria = "IS107";
        nombreMateria = "Ingeniería de Software";
        docente = "Ing. Pérez";
        salon = "C2";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class DiscretasPrototype : ExamenPrototype
{
    public DiscretasPrototype()
    {
        claveMateria = "MAT108";
        nombreMateria = "Matemáticas Discretas";
        docente = "Dr. Sánchez";
        salon = "D1";
    }

    public override ExamenPrototype Clone()
    {
        return (ExamenPrototype)this.MemberwiseClone();
    }
}

class Program
{
    static void Main()
    {
        ExamenPrototype patrones = new PatronesPrototype();
        ExamenPrototype programacion = new ProgramacionPrototype();
        ExamenPrototype bd = new BaseDatosPrototype();
        ExamenPrototype redes = new RedesPrototype();
        ExamenPrototype so = new SOPrototype();
        ExamenPrototype ia = new IAPrototype();
        ExamenPrototype isw = new ISPrototype();
        ExamenPrototype discretas = new DiscretasPrototype();

        // CLONACIÓN
        ExamenPrototype e1 = patrones.Clone();
        e1.SetGrupo("1A");

        ExamenPrototype e2 = patrones.Clone();
        e2.SetGrupo("1B");

        ExamenPrototype e3 = programacion.Clone();
        e3.SetGrupo("2A");

        ExamenPrototype e4 = bd.Clone();
        e4.SetGrupo("3A");

        ExamenPrototype e5 = redes.Clone();
        e5.SetGrupo("3B");

        ExamenPrototype e6 = so.Clone();
        e6.SetGrupo("4A");

        ExamenPrototype e7 = ia.Clone();
        e7.SetGrupo("5A");

        ExamenPrototype e8 = discretas.Clone();
        e8.SetGrupo("1C");

        e1.Mostrar();
        e2.Mostrar();
        e3.Mostrar();
        e4.Mostrar();
        e5.Mostrar();
        e6.Mostrar();
        e7.Mostrar();
        e8.Mostrar();
    }
}
```
# Ejecución

[![image.png](https://i.postimg.cc/W47VHrXW/image.png)](https://postimg.cc/Y4jT44cY)

[![image.png](https://i.postimg.cc/pV5W29TB/image.png)](https://postimg.cc/kD93sgWV)
---

## Uso de Herencia

La herencia se utiliza cuando la clase `Examen` hereda de la clase `ExamenPrototype`.

```csharp
class Examen : ExamenPrototype
```

Esto permite reutilizar los atributos y métodos definidos en la clase base.

---

## Uso de Clonación

La clonación se implementa mediante el método `Clone()`.

```csharp
public override ExamenPrototype Clone()
{
    return (ExamenPrototype)this.MemberwiseClone();
}
```

Este método crea una copia del objeto actual, permitiendo generar nuevos exámenes a partir de uno existente.

---

## Uso de Datos Protegidos

Los atributos se declaran como `protected`.

```csharp
protected string materia;
protected string clave;
protected string docente;
protected string salon;
protected string grupo;
```

Esto permite que las clases hijas puedan acceder a estos atributos sin exponerlos directamente a otras clases.

---

## Conclusión

El patrón de diseño **Prototype** permite crear nuevos objetos mediante la clonación de instancias existentes. En esta práctica se desarrolló un sistema de creación de exámenes para diferentes materias en el que se comparten atributos comunes como la materia, la clave, el docente y el salón.

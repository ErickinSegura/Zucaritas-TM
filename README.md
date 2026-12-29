<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/portada-oscuro.svg">
  <img src=".github/readme/portada-claro.svg" alt="Gamificación de AWAQ" width="100%">
</picture>
</p>

Videojuego que capacita a futuros biomonitores en métodos de muestreo, con una aplicación web para seguir su progreso.

<p>
<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/tecnologias-movil.svg">
  <img src=".github/readme/tecnologias.svg" alt="Unity, C#, ASP.NET, MySQL">
</picture>
</p>

![Panel web con el progreso por tipo de especie, junto al inicio de sesión del videojuego](.github/readme/captura.png)

## <img src=".github/readme/icono-tortuga.svg" alt="" width="30" align="top"> Qué es

Los biomonitores de AWAQ aprenden a registrar especies en campo, y cada tipo de especie tiene su propio método de muestreo. Esa capacitación solo existía en manuales físicos. Este proyecto la convierte en un videojuego y suma una web para revisar el avance de cada persona. Lo hicimos para la materia TC2005B del Tec de Monterrey.

## <img src=".github/readme/icono-ciervo.svg" alt="" width="30" align="top"> Qué hace

Hay seis tipos de muestreo, cada uno con su propia escena:

| <img src=".github/readme/icono-aves.svg" alt="" width="56"> | <img src=".github/readme/icono-insectos.svg" alt="" width="56"> | <img src=".github/readme/icono-mamiferos.svg" alt="" width="56"> | <img src=".github/readme/icono-reptiles.svg" alt="" width="56"> | <img src=".github/readme/icono-vegetacion.svg" alt="" width="56"> | <img src=".github/readme/icono-rastros.svg" alt="" width="56"> |
|:---:|:---:|:---:|:---:|:---:|:---:|
| &nbsp;&nbsp;&nbsp;Aves&nbsp;&nbsp;&nbsp; | Insectos | Mamíferos | Reptiles | Vegetación | Rastros |

- **Tutorial y enciclopedia:** enseñan cómo jugar y reúnen información de las especies.
- **Progreso guardado:** cada registro y puntaje se envía a la API con la cuenta del jugador.
- **Aplicación web:** los participantes ven su avance y los administradores dan de alta usuarios y consultan el de todos.

## <img src=".github/readme/icono-armadillo.svg" alt="" width="30" align="top"> Cómo funciona

| Carpeta | Qué contiene |
|---|---|
| `Videojuego/GamiAwaq` | El juego, en Unity |
| `Web/AWAQApi` | La API que conecta el juego con la base de datos MySQL |
| `Web/AWAQPagina` | La aplicación web, con Razor Pages |

## <img src=".github/readme/icono-camello.svg" alt="" width="30" align="top"> Cómo correrlo

- **Videojuego:** abre `Videojuego/GamiAwaq` con Unity 2022.3.19f1 y ejecuta la escena `MainMenu`.
- **API y web:** necesitas .NET 6 y una base de datos MySQL propia. El repositorio no incluye el esquema de la base de datos.

```bash
git clone https://github.com/ErickinSegura/Zucaritas-TM.git
cd Zucaritas-TM
dotnet run --project Web/AWAQApi
dotnet run --project Web/AWAQPagina/AWAQPagina
```

## <img src=".github/readme/icono-suricata.svg" alt="" width="30" align="top"> Equipo

Zucaritas: [Erick Segura Sánchez](https://github.com/ErickinSegura), [Saúl Emilio Delgado Garza](https://github.com/Saul0Delgado), [Adolfo Humberto González González](https://github.com/AdolfoGzz) y [Hervey Navarro Olazarán](https://github.com/herveynavarro04).

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pie-oscuro.svg">
  <img src=".github/readme/pie-claro.svg" alt="" width="100%">
</picture>
</p>

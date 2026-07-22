# Bazzite KDE + AMD RX 7600 + Ryzen 5 5500

## Guía de postinstalación para Gaming

### Hardware

  Componente   Modelo
  ------------ ---------------------------------
  CPU          AMD Ryzen 5 5500
  GPU          AMD Radeon RX 7600
  RAM          16 GB DDR4
  SO           Bazzite Stable 44 (Kinoite KDE)

## Actualizar el sistema

``` bash
ujust update
```

Reinicia el equipo.

Luego:

``` bash
flatpak update
```

## Configurar KDE

-   Resolución nativa
-   Frecuencia máxima del monitor
-   Adaptive Sync (FreeSync): **Siempre**
-   Perfil de energía: **Rendimiento**

## Steam

En **Settings → Compatibility**:

-   Enable Steam Play
-   Enable Steam Play for all titles
-   Compatibilidad: **Proton Experimental**

## Proton GE

``` bash
flatpak install flathub net.davidotek.pupgui2
```

Instala la última versión de GE-Proton con ProtonUp-Qt.

## Final Fantasy XIV (Launcher oficial)

``` bash
flatpak install flathub dev.goats.xivlauncher
```

## Aplicaciones recomendadas

### Discord

``` bash
flatpak install flathub com.discordapp.Discord
```

### Heroic (Opcional)

``` bash
flatpak install flathub com.heroicgameslauncher.hgl
```

### Bottles (Opcional)

``` bash
flatpak install flathub com.usebottles.bottles
```

## Verificar GPU

``` bash
glxinfo -B
```

Debe mostrar tu RX 7600 y el controlador RADV.

## Verificar Vulkan

``` bash
vulkaninfo --summary
```

## MangoHUD

Si está instalado, en Steam agrega como opción de lanzamiento:

``` text
mangohud %command%
```

## Mantenimiento

Actualizar sistema:

``` bash
ujust update
```

Actualizar Flatpaks:

``` bash
flatpak update
```

## Juegos probados

-   Final Fantasy XIV
-   Atomic Heart
-   Bayonetta
-   NieR: Automata
-   Warhammer 40,000: Space Marine 2

## Filosofía

Instala solo las aplicaciones que realmente uses. Bazzite ya incorpora
la mayoría de optimizaciones necesarias para gaming con hardware AMD.

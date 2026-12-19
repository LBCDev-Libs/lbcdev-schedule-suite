# LBCDev Schedule Suite

🚧 **Pre-1.0** · Suite de paquetes para **horarios de apertura** y **reservas por franjas** (huecos de media hora o de una hora) en Laravel y Filament.

Este repositorio es un monorepo de referencia: cada paquete vive en su propio repositorio y aquí se agrupan como submódulos git, igual que la suite de mapas (`lbcdev-filament-maps-suite`).

## Paquetes

| Paquete | Descripción | Estado |
|---|---|---|
| [schedule-core](packages/schedule-core) | Núcleo puro (sin Laravel): rangos, horario semanal, excepciones por fecha o rango, temporadas, franjas nocturnas y generador de huecos con capacidad, apoyado en `spatie/opening-hours` | ✅ 0.2.0 |
| [laravel-opening-hours](packages/laravel-opening-hours) | Horarios persistidos para modelos Eloquent: semana, excepciones, temporadas, política sin horario | ✅ 0.2.0 |
| [laravel-slot-booking](packages/laravel-slot-booking) | Huecos reservables, capacidad y reservas atómicas | ✅ 0.1.0 |
| filament-opening-hours | Editor de horarios para Filament 4 y 5 (semana, excepciones, temporadas y calendario anual) | ✅ v0.3.0 |
| filament-slot-booking | Selector de huecos y gestión de reservas para Filament 4 y 5 | ✅ v0.1.0 |

## Dependencias entre paquetes

```
schedule-core  ←  laravel-opening-hours  ←  filament-opening-hours
      ↑
      └────────  laravel-slot-booking    ←  filament-slot-booking
```

## Instalación

Mientras los paquetes no estén en Packagist se instalan desde GitHub con repositorios VCS (ver `composer.json` de este repo):

```bash
composer require lbcdev/schedule-suite
```

O solo los paquetes necesarios, por ejemplo `composer require lbcdev/laravel-opening-hours`.

## Desarrollo

```bash
git clone --recursive https://github.com/LBCDev-Libs/lbcdev-schedule-suite.git
# o, si ya está clonado
git submodule update --init --recursive
```

Cada paquete tiene su propio CI (PHP 8.2–8.4, Laravel 12 y 13; los de Filament, además, Filament 4 y 5). Laravel 11 no está soportado: Composer bloquea todas sus versiones por avisos de seguridad.

## Primer consumidor

Turnómetro (Ayuntamiento de Almonte) sustituirá su tabla `horarios_oficina` por `laravel-opening-hours`.

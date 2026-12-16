# cosmic-viewer en COSMIC

Categoría: Aplicaciones

## Rol en COSMIC
Visor de imágenes de COSMIC.

## Relación con otros componentes
App libcosmic acotada; buena para UI y manejo de archivos.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: Workspace en `Cargo.toml`; revisa `src/` y `justfile`.

Dificultad orientativa: ★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-viewer` · Upstream: `pop-os/cosmic-viewer`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`

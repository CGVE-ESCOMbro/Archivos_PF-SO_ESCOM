# Proyecto Final: Sistema de Archivos Virtual basado en nodos-i

## Requisitos
- Sistema UNIX o Windows
- GCC
- No requiere bibliotecas externas

## Compilación
```bash
gcc vfs.c -o proyecto
```

## Uso

Formatear un disco de 8 MB:
```bash
./proyecto formatear sistema.vfs 8
```
Forzar el formateo sin confirmación:
```bash
./proyecto formatear sistema.vfs 8 -f
```

Copiar del sistema real al VFS:
```bash
./proyecto copiar rv sistema.vfs ./documento.pdf doc_clase.pdf
```

Extraer del VFS al sistema real:
```bash
./proyecto copiar vr sistema.vfs doc_clase.pdf ./copia_documento.pdf
```

Eliminar un archivo virtual:
```bash
./proyecto borrar sistema.vfs doc_clase.pdf
```

Listar archivos y estadísticas:
```bash
./proyecto listar sistema.vfs
```

## Diseño del disco

- Bloque de 1024 bytes.
- Superbloque en el bloque 0.
- Bitmap de nodos-i en el bloque 1.
- Bitmap de datos a partir del bloque 2.
- 128 nodos-i de 64 bytes.
- Directorio raíz de 128 entradas de 32 bytes.
- Área de datos al final del archivo.

Los apuntadores almacenan números de bloque absolutos del archivo `.vfs`.
Cada nodo-i dispone de 10 apuntadores directos, uno indirecto simple y uno
indirecto doble. Los bloques de índices también se reservan en el bitmap del
área de datos.

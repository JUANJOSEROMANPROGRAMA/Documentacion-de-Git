# Alias o atajos para comandos

### Configuracion global de los atajos

```
git config --global alias.s "status --short"
```

donde **S** es el nuevo atajo y el comando entre comillas la linea predeterminada de git

### Algunos ataos utiles usados por mi

1. git log

   ```
   git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all"


   ```

se mostrara de la siguiente manera

![1785959464238](images/02-Alias/1785959464238.png)

### Mis alias personales

1. `alias.s`

   ```
   git config --global alias.s "status --short"
   ```

   alias corto para ver el estado con formato compacto.

2. `alias.l`

   ```
   git config --global alias.l "log --oneline"
   ```

   alias para un historial de commits en una sola línea.

3. `alias.lg`

   ```
   git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all"
   ```

   alias para un log gráfico y decorado con formato detallado.

4. `alias.rf`

   ```
   git config --global alias.rf reflog
   ```

   alias para ver el reflog.

5. `alias.r`

   ```
   git config --global alias.r reflog
   ```

   otro alias para ver el reflog.

6. `alias.br`

   ```
   git config --global alias.br branch
   ```

   alias para listar y manejar ramas.

7. `alias.c`

   ```
   git config --global alias.c clear
   ```

   alias para limpiar la pantalla de la terminal.

8. `alias.sl`

   ```
   git config --global alias.sl "stash list"
   ```

   alias para ver la lista de stashes.

9. `alias.sp`

   ```
   git config --global alias.sp "stash pop"
   ```

   alias para aplicar y eliminar el último stash.

10. `alias.sch`

   ```
   git config --global alias.sch "stash clear"
   ```

   alias para borrar todos los stashes.

11. `alias.sb`

   ```
   git config --global alias.sb "status -sb"
   ```

   alias para ver el estado con rama y resumen corto.

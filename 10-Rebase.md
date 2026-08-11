# Rebase

comando utilizado cuando el rebase queda en progreso

```rm
Remove-Item -Recurse -Force .git\rebase-merge
```

![1786001036061](images/10-Rebase/1786001036061.png)

![1786001059036](images/10-Rebase/1786001059036.png)



Cómo dejar todo en una sola línea nuevamente
Como el código en main ya es el definitivo y lo subiste a la nube con éxito (forced update), solo debemos decirle a tu rama de pruebas que alcance a main:
Paso 1: Cambia a tu rama secundaria.
git switch rama-pruebas


Paso 2: Oblígala a ser exactamente igual a tu rama principal (esto borrará el commit viejo y la pondrá al nivel de main).
git reset --hard main


Paso 3: Actualiza la rama de pruebas en GitHub (ya que en tu historial se ve que origin/rama-pruebas se quedó varias horas atrás).
git push origin rama-pruebas --force

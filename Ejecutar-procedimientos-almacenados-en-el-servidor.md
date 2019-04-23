## Subir los procedimientos

Para ejecutar procedimientos almacenados en el servidor, deben enviar sus procedimientos almacenados por Filezilla a su servidor tal como lo hacen con la entrega de proyecto. Por ejemplo, consideren el siguiente archivo `proc1.sql`:

```SQL
CREATE OR REPLACE FUNCTION insertar_persona (rut varchar, nombre varchar, apellido varchar)
RETURNS void AS
$$
BEGIN
    INSERT INTO Personas VALUES (rut, nombre, apellido);
END
$$ language plpgsql
```

Ese archivo deben moverlo por Filezilla al servidor.

## Conectarse a la base de datos

Para conectarse a la base de datos primero deben entrar por ssh a su servidor y comprobar que su archivo `proc1.sql` está ahí. Si usan el comando `ls` en el servidor deberían ser capaz de verlo. Luego vamos a utilizar una base de datos especial para los procedimientos almacenados. Estas bases de datos se llaman `grupoxxstored1` y `grupoxxstored2`. Entonces, cada integrante del `grupoxx` (donde xx es el número de grupo) puede acceder al servidor con el comando:

```
psql grupoXXstoredY
```

donde XX es el número de grupo e Y puede ser 1 o 2. La base de datos 1 le corresponde al alumno con el apellido de más bajo orden lexicográfico.

## Cargar y correr el procedimiento

Para cargar el procedimiento basta con correr dentro de Postgres el comando:

```SQL
\i proc1.sql
```

Luego para correr el procedimiento, basta correr:

```SQL
SELECT insertar_persona('a', 'b', 'c');
```

**Ojo**: la tabla persona debe existir.

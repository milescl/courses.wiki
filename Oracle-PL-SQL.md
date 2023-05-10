# VARRAY
```sql
SET SERVEROUTPUT ON
DECLARE
    -- DECLARAR TIPO VARRAY
    TYPE arr_porc_movilizacion IS VARRAY(3) OF NUMBER(10,2);
    -- DECLARAR VARIABLE E INICIALIZAR
    porc_movilizacion arr_porc_movilizacion := arr_porc_movilizacion(TO_NUMBER('0,05'),TO_NUMBER('0,03'));
BEGIN
    --IMPRIMIR EL PRIMER ELEMENTO
    dbms_output.put_line(porc_movilizacion(1));
END;
```
# VARRAY
```sql
**DECLARE**
    -- DECLARAR TIPO VARRAY
    TYPE arr_porc_movilizacion IS VARRAY(5) OF NUMBER;
    -- DECLARAR VARIABLE
    porc_movilizacion arr_porc_movilizacion;
**BEGIN**
    --INICIALIZAR ARRAY CON VALORES
    porc_movilizacion := arr_porc_movilizacion(0.05,0.02,0.03,0.05,0.07);
**END;**
```
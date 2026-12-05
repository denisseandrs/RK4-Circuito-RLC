# Interpolación: Lagrange vs. Diferencias Divididas de Newton

**Asignatura:**  Métodos Numéricos - Unidad 5
**Institución:** Instituto Tecnológico Superior de Xalapa, Ingeniería en Sistemas Computacionales
**Docente:** Víctor Hugo Vásquez Herrera
**Alumno:** ANDRES GARRIDO DENISSE ITZEL  237O01142

# RK4 vectorial - Circuito RLC serie

## Sistema equivalente

y1' = y2
y2' = -0.4 y2 - y1
Y(0) = [1.0, 0.0]

## Clonar

```bash
git clone https://github.com/denisseandrs/RK4-Circuito-RLC.git
cd https://github.com/denisseandrs/RK4-Circuito-RLC.git
```

## Compilar

```bash
javac RK4CircuitoRLC.java
```

## Ejecutar

```bash
java RK4CircuitoRLC          # h = 0.2 (por defecto)
java RK4CircuitoRLC 0.1      # h = 0.1
java RK4CircuitoRLC 0.05     # h = 0.05
```

Se calculan nPuntos = 25 puntos después del inicial. Requiere JDK 8 o superior.

## Salida (h = 0.2)

```
RK4 vectorial - Circuito RLC serie (h = 0.20, nPuntos = 25)
n	 t_n	 y1 (Carga)	 y2 (Corr)	 q_exacta	 Error abs
-------------------------------------------------------------------------
0	 0.00	 1.000000	 0.000000	 1.000000	 0.00e+00
1	 0.20	 0.980589	 -0.190929	 0.980587	 2.01e-06
2	 0.40	 0.925102	 -0.359864	 0.925097	 4.46e-06
3	 0.60	 0.838436	 -0.502025	 0.838429	 7.05e-06
4	 0.80	 0.726310	 -0.614021	 0.726301	 9.49e-06
5	 1.00	 0.594978	 -0.693883	 0.594966	 1.15e-05
6	 1.20	 0.450946	 -0.741020	 0.450934	 1.29e-05
7	 1.40	 0.300711	 -0.756142	 0.300698	 1.34e-05
8	 1.60	 0.150505	 -0.741131	 0.150492	 1.31e-05
9	 1.80	 0.006080	 -0.698880	 0.006068	 1.19e-05
10	 2.00	 -0.127475	 -0.633100	 -0.127484	 9.69e-06
11	 2.20	 -0.245878	 -0.548122	 -0.245884	 6.72e-06
12	 2.40	 -0.345757	 -0.448676	 -0.345760	 3.08e-06
13	 2.60	 -0.424711	 -0.339686	 -0.424710	 1.04e-06
14	 2.80	 -0.481323	 -0.226060	 -0.481318	 5.43e-06
15	 3.00	 -0.515142	 -0.112509	 -0.515132	 9.86e-06
16	 3.20	 -0.526624	 -0.003377	 -0.526610	 1.41e-05
17	 3.40	 -0.517047	 0.097494	 -0.517029	 1.79e-05
18	 3.60	 -0.488396	 0.186875	 -0.488375	 2.11e-05
19	 3.80	 -0.443236	 0.262225	 -0.443212	 2.35e-05
20	 4.00	 -0.384566	 0.321735	 -0.384541	 2.50e-05
21	 4.20	 -0.315673	 0.364343	 -0.315647	 2.55e-05
22	 4.40	 -0.239982	 0.389717	 -0.239957	 2.49e-05
23	 4.60	 -0.160915	 0.398208	 -0.160892	 2.34e-05
24	 4.80	 -0.081762	 0.390790	 -0.081741	 2.08e-05
25	 5.00	 -0.005562	 0.368970	 -0.005544	 1.75e-05

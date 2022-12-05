# Reporte del perfilamiento de la app
También se evidencia la realización de un perfilamiento de la aplicación usando 2 dispositivos Android
En este perfilamiento se prueban las opciones de consulta de álbumes, artistas, coleccionistas y premios, tambien se realiza las pruebas sobre las historias de crear albumes y premios


## Huawei con API 29

### Consulta de Albumes
#### CPU
![albumes_cpu](https://user-images.githubusercontent.com/3289138/205558179-0a7fa03c-23bf-4d7d-9e97-ada0036a39aa.png)

#### RAM
![albumes_ram](https://user-images.githubusercontent.com/3289138/205558201-f92db423-4ceb-4c7e-b971-8c13c8952c1b.png)

#### ENERGY
![albumes_energy](https://user-images.githubusercontent.com/3289138/205558258-5602b97b-e2d1-4753-b4f8-059ee6590738.png)

#### Resultados

| Metrica | Valor| Comentario|
| ----------- | ----------- | ----------- |
| CPU| Menor 30%| No hace uso intensivo de la CPU, Solo consume cpu al entrar al listado de albumes o al consulta 1 en particular |
| RAM| 92MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es my bajo|
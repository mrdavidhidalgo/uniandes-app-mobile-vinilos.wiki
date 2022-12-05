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
| CPU| Menor 30%| No hace uso intensivo de la CPU, Solo consume cpu al entrar al listado de albumes o al consultar 1 en particular |
| RAM| 92MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es bajo|



### Consulta de Artistas
#### CPU
![artista_cpu](https://user-images.githubusercontent.com/3289138/205559392-29b7b435-fefc-4969-aa8f-9bf51c970f0a.png)

#### RAM
![artista_ram](https://user-images.githubusercontent.com/3289138/205559412-b5387e46-ba10-4910-868b-554936de4b29.png)

#### ENERGY
![artista_energy](https://user-images.githubusercontent.com/3289138/205559440-de796e19-f987-4bbe-b506-4e97c866db93.png)

#### Resultados

| Metrica | Valor| Comentario|
| ----------- | ----------- | ----------- |
| CPU| Menor 20%| No hace uso intensivo de la CPU, Solo consume cpu al entrar al listado de artistas o al consulta 1 en particular |
| RAM| 112MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es bajo|


### Consulta de Coleccionistas
#### CPU
![coleccionista_cpu](https://user-images.githubusercontent.com/3289138/205559701-eb46220f-1393-420f-b4cf-e4606ec67e20.png)

#### RAM
![colccionista_ram](https://user-images.githubusercontent.com/3289138/205559711-6205f516-7a76-49a8-b0d5-0616c0bacfb3.png)


#### ENERGY

![coleccionista_energy](https://user-images.githubusercontent.com/3289138/205559734-c801ad88-b5f9-4add-b429-9ec8cbf5314d.png)

#### Resultados

| Metrica | Valor| Comentario|
| ----------- | ----------- | ----------- |
| CPU| Menor de  25%| No hace uso intensivo de la CPU, Solo consume cpu al iniciar las actividades |
| RAM| 92MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es bajo, aunque se presento un pico medio al buscar el listado de coleccionistas|



### Consulta de Premios
#### CPU
![premios_listar](https://user-images.githubusercontent.com/3289138/205560544-d0b02f9f-2b1a-4a88-ab08-ff2e15dc8fc9.png)

#### RAM
![premios_listar_ram](https://user-images.githubusercontent.com/3289138/205560556-c386e784-2d5b-4b9b-8c4a-f9c384bef746.png)

#### ENERGY
![premios_listar_energy](https://user-images.githubusercontent.com/3289138/205560576-77b6bfc1-43e5-405b-a6a1-bfce6b1ecaf2.png)

#### Resultados

| Metrica | Valor| Comentario|
| ----------- | ----------- | ----------- |
| CPU| Menor de 10%| No hace uso intensivo de la CPU |
| RAM| 75MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es bajo, aunque se presento un pico medio al iniciar la actividad|

### Crear Album
#### CPU
![albumes_create_cpu](https://user-images.githubusercontent.com/3289138/205560860-0e9bb6ee-40dc-4201-96b7-fe2931a40273.png)


#### RAM
![albumes_create_ram](https://user-images.githubusercontent.com/3289138/205560866-399083c6-e976-4ec4-8e9c-dfb3a5d4a4e8.png)


#### ENERGY
![albumes_energy](https://user-images.githubusercontent.com/3289138/205560875-9ed968ae-ff66-4751-b767-fdc440a5910d.png)
#### Resultados


| Metrica | Valor| Comentario|
| ----------- | ----------- | ----------- |
| CPU| Menor de 25%| No hace uso intensivo de la CPU, solo se presentan algunos picos por debajo de 25% |
| RAM| 105MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es bajo, aunque se presento un pico medio al iniciar la actividad|

### Crear Premio
#### CPU
![premios_crear_cpu](https://user-images.githubusercontent.com/3289138/205561364-2d32fce3-7f62-47f3-9784-5f51b237c3e1.png)

#### RAM
![premios_crear_ram](https://user-images.githubusercontent.com/3289138/205561369-f2b827d1-bca8-4c12-b729-7e284a6d0434.png)


#### ENERGY
![premios_crear_energy](https://user-images.githubusercontent.com/3289138/205561376-0e662e10-f04c-472e-a2fe-ba6d0e5a488e.png)

#### Resultados

| Metrica | Valor| Comentario|
| ----------- | ----------- | ----------- |
| CPU| Menor de 15%| No hace uso intensivo de la CPU|
| RAM| 83MB|Utiliza muy poca ram la actividad|
| Energy| Light        | El consumo de energia es bajo|
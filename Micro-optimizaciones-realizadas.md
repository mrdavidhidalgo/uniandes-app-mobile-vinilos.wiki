## Micro-optimizaciones

Entre las micro-optimizaciones realizadas se pueden observar:
### Se eliminan recursos que no se estaban usando:
![image](https://user-images.githubusercontent.com/3289138/202959789-569e441e-a155-4f69-8434-954a1f7ec3b8.png)

### Se reduce el tamaño del APK eliminado dependencias no utilizadas
![image](https://user-images.githubusercontent.com/3289138/202959991-3aa56a09-42f5-425c-a337-2ff27383e348.png)


### Se evita el repintado de pixeles 
![image](https://user-images.githubusercontent.com/3289138/202960144-3c9e645d-17ae-41ae-aef9-4cfd6b0712f9.png)

## Reporte del perfilamiento de la app
También se evidencia la realización de un perfilamiento de la aplicación usando 3 dispositivos Android
En este perfilamiento se prueban las opciones de consulta de álbumes, artistas y coleccionistas antes y después de las micro-optimizaciones y el ajuste para cache.

### Huawei con API 29
#### Antes
![pre](https://user-images.githubusercontent.com/3289138/202960913-742a3662-f22f-4bf7-b504-bdc7c3ea8b06.png)

![pre_red](https://user-images.githubusercontent.com/3289138/202961221-bc58b373-0939-4007-91b7-3af8c0014a6e.png)

##### Después
![post](https://user-images.githubusercontent.com/3289138/202961234-0559f51a-4946-434d-85e6-0de4d793f1c1.png)
![post_red](https://user-images.githubusercontent.com/3289138/202961239-f12bad08-ba83-42ab-a6ef-6b8aba66bd67.png)


### Xiaomi con API 30
#### Antes
![pre](https://user-images.githubusercontent.com/3289138/202962643-7c0d89bf-3807-476c-993c-e61fce01195a.png)
![pre_red](https://user-images.githubusercontent.com/3289138/202962836-bd1da670-734e-4bfe-8a44-8db310cc9a4c.png)


##### Después
![post](https://user-images.githubusercontent.com/3289138/202962849-873c9bf1-e9d2-4006-ad46-af376f2b97af.png)


### Samsung con API 31

#### Antes
![pre](https://user-images.githubusercontent.com/3289138/202963042-cea4ecf1-6185-4ac5-b796-01e4012b93ac.png)
![pre_red](https://user-images.githubusercontent.com/3289138/202963056-0653ef7c-7032-4d3e-a7a7-07fe580502cb.png)

##### Después

![post](https://user-images.githubusercontent.com/3289138/202963075-e10ea7f7-fe5c-4ef3-a5e9-160022200a6e.png)

![post_red](https://user-images.githubusercontent.com/3289138/202963081-42228874-5266-49dc-b2de-6e3a0e8f061d.png)

#### Hallazgos:
Se encuentra que las micro-optimizaciones no mejoran disminuyen el uso de RAM, pero si se observa que disminuye el uso de la CPU y el uso de red, esto por las optimizaciones de cache.



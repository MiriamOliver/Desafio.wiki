## **CABECERA**

Se divide en dos partes en el lado izquierdo está el logo, y en la parte derecha el buscador, el botón de cambiar el tema y el perfil.
A la parte que contiene el logo le hemos puesto un float left para enviarlo a la parte izquierda y la parte del buscador y el perfil un float right para enviarlo a la derecha

![image](https://user-images.githubusercontent.com/113903347/199608548-14da3a3a-bc87-4f6a-9cc3-4c2ae7a17bd8.png)

![image](https://user-images.githubusercontent.com/113903347/199608802-59b2b22b-5f4a-44f4-ac03-5433558ab2b5.png)



## **MENÚ VERTICAL - PC**

Hemos puesto un menú de pestañas para la versión vertical, que la cambiar de tema cambia a un menú de botones. Con la utilización de row y columns ocupa un ancho de 2 columnas.

![image](https://user-images.githubusercontent.com/113903347/199608949-ec6ed1b1-9e6f-4550-a993-a3b52930fc22.png)

![image](https://user-images.githubusercontent.com/113903347/199609120-0c0dd52c-92ef-4486-beb8-5be8c7e5d9bb.png)



## **MENU HORIZONTAL - PC**

En está versión el menú se sitúa en la cabecera. se ha utilizado display: inline-block en los li para que se queden en una linea y float left en le div que contiene el menú

![image](https://user-images.githubusercontent.com/113903347/199610258-1a4b4530-5a90-4479-85b6-8d7123ea7e80.png)

![image](https://user-images.githubusercontent.com/113903347/199610370-b2461d34-0a15-4e10-bf62-9debe874f7f6.png)



## **MENÚ MÓVIL**

En la versión móvil se ocultan los menús del pc y en su lugar se sustituyen por un menú hamburguesa desplegable. Para ello se utiliza display:none o display block. Cuando queramos que se vea el menu hamburguesa y no los otros menus utilizamos display: none para ocultar los otros y display block para que se visualice el menú hamburguesa.
![image](https://user-images.githubusercontent.com/113903347/199609296-db3de6f0-a77f-4e6c-81d8-d0f32bdbef98.png)

Cuando se hace grande la pantalla el menú hamburguesa desaparece

![image](https://user-images.githubusercontent.com/113903347/199609411-6329ce55-ccef-4e32-8afe-2bbfe4b2544b.png)

Cuando se hace pequeña la pantalla, los menús vertical y horizontal desaparecen

![image](https://user-images.githubusercontent.com/113903347/199609832-99d473f5-53ac-405a-ba1f-22f328388cb6.png)
 


## **MENÚ DESPLEGABLE**

Tanto el menú hamburguesa como el perfil son desplegables. Utilizando el hover tanto para el menú hamburguesa como el del perfil hacemos que aparezca el submenu con visibility : visible y opacity:1 en la clase que contiene el submenu. 
Para que desaparezca ponemos visibility: hidden y opacity: 0.

![image](https://user-images.githubusercontent.com/113903347/199610535-bf3ecc4d-8dce-4b02-a15a-21154011a10a.png)

![image](https://user-images.githubusercontent.com/113903347/199610649-40d15d89-c512-40a1-bc69-1173c76852e6.png)



## **MENÚ ACORDEÓN**

Para el modal hemos utilizado un menú acordeón para ellos hemos utilizado las propiedades display:none y display:block. Mediante javascript le damos la orden de ocultar (display:none) o visualizar (display:block) la información pulsando en los textos.

![image](https://user-images.githubusercontent.com/113903347/199611115-89d6baa0-b7e2-4919-951f-29a4903256fa.png)

![image](https://user-images.githubusercontent.com/113903347/199611583-ea0ae53c-87b3-494b-9e54-34784cf45a95.png)

![image](https://user-images.githubusercontent.com/113903347/199611704-25fde672-14ed-4dd5-afb3-6235940fad3b.png)



## **COMPONENTES ADICIONALES DE SKELETON**

Se ha utilizado las media queries y las medidas de las columnas para posicionar y dar tamaño a los elementos.

Por ejemplo, para crear los paneles hemos utilizado una columna de doce que contuviese el menú vertical y el contenedor de los tableros dándoles tamaño de 2 columnas al menú vertical y 10 al contenedor de los tableros. Dentro del contenedor de los tableros hemos hecho 3 columnas para los paneles, de un tamaño de 4 columnas. Para las tarjetas que contienen los paneles les hemos puesto un tamaño de 12 columnas. 

![image](https://user-images.githubusercontent.com/113903347/199612005-1efe2301-f3d8-4d44-8258-f1c8d1e1efdf.png)

![image](https://user-images.githubusercontent.com/113903347/199612161-edc8b9d5-bbb5-4bbe-bfe8-fbe368bcd817.png)






![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/logo.png)

Atrapa un  millón es un juego de cultura general en el que el usuario comenzará con un millón de euros, y mediante la toma de decisiones ante preguntas de cultura general irá progresando en la partida. El objetivo principal del juego es conseguir llegar al final (última pregunta) con la mayor cantidad de dinero posible.
**1.- Descripción del juego**
Al iniciar la partida, el usuario se encontrará con un menú que tiene cuatro opciones:

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/inicio.wiki.png)

La primera opción del menú es iniciar sesión para jugar. Si el jugador escoge esta opción, deberá tener una cuenta que haya sido creada previamente. El programa requerirá el nombre de usuario y la contraseña correspondientes y, en caso de que coincida con uno ya existente, se podrá dar comienzo a la partida.

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/iniciar%20sesion.png)

La segunda opción del menú de inicio es registrarse. El usuario deberá crear una nueva cuenta introduciendo el nombre de usuario y contraseña. Una vez creados el nombre y contraseña válidos, el usuario podrá empezar la partida.

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/registrarse.png)

La tercera opción del menú de inicio son las instrucciones del juego. Al elegirla el jugador recibirá la información necesaria como para poder jugar y a su vez, se desplegará un submenú con tres opciones, dos de ellas son posibles dudas que puedan quedar y la tercera sirva para volver al menú de inicio.

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/instrucciones.png)

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/tipos%20de%20preguntas.png)

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/sobre%20el%20dinero.png)

La última opción del menú de inicio es salir, que sirve para salir del juego y finalizar el programa.

Una vez comience el juego el usuario encontrará una serie de preguntas que deberá contestar acertadamente para poder progresar en el juego.

**IMAGENES PREGUNTAS 1 y 2**

Dependiendo de las respuestas dadas, el jugador irá perdiendo más o menos dinero. Cuando el usuario se quede sin dinero o termine de resolver la batería de preguntas, habrá terminado la partida.

**IMAGENES FINALIZACIÓN DE PARTIDA (sin dinero y después de resolver todas las preguntas)**

**2.- Funcionalidad**
Para hacer este programa se han usado las librerías stdio.h para poder usar las funciones de entrada (scanf() y fflush()) y salida (printf()) ; y string.h para poder usar la función strcmp.

Todo el menú y las preguntas del juego están englobadas en un bucle do-while que cumple la función de evitar que el programa dé error si el usuario se confunde de opción e introduce una letra incorrecta por teclado.

La función menú  imprime el menú y sus opciones para que el usuario escoja una de ellas. La opción escogida se guarda en la variable char respuesta y al salir de la función el programa lee lo tecleado por el usuario.

printf("ATRAPA UN MILLON\n Bienvenido al menu opciones:\n ");
		printf("\nIntroduce la opcion:\n");
		printf("._____________________________.\n");
		printf("|a-Iniciar sesion para jugar  |\n");
		printf("|b-Registrarse                |\n");
		printf("|c-Intrucciones               |\n");
		printf("|d-Salir                      |\n");
		printf("|_____________________________|\n");
	
		fflush(stdin);
		scanf("%c",&respuesta);

El menú inicial ha sido programado con switch-case con cuatro casos distintos: 
En el primero, se inicia sesión para jugar, se llama al fichero usuarios mediante la instrucción aumfichero= fopen("datosUsuarios.txt","r") que abre el fichero datosUsuarios.txt que ha creado anteriormente el usuario y lee todos los datos que hay en el fichero en un vector estructura struct usuario (nombreUsuario[200] y contrasena[200]). En caso de que no haya fichero, la función devolverá un 0, si por lo contrario sí existe el fichero, el programa continuará con normalidad como se relata a continuación. Si se encuentra el fichero, el programa pedirá los datos de inicio de sesión al usuario, el nombre y la contraseña; a continuación los comparará con todos los hallados en el fichero datosUsuarios.txt de forma que si coinciden con otros se permite el inicio de sesión, de lo contrario se avisa de un posible error cometido por el usuario y se vuelve a realizar este paso.
	aumfichero= fopen("datosUsuarios.txt","r");
	if(aumfichero==NULL){
	printf("No se ha podido encontrar el fichero\n");
	return 0;

	i=0;
	while(fscanf(aumfichero,"%s %s",&u[i].nombreUsuario ,&u[i].contrasena)!=EOF){
		numUsuario++;
		i++;
	}
	printf("Hay %d usuarios registrados\n",numUsuario);
	fclose(aumfichero);

do{
	printf("Introduzca  nombre de usuario:\n");
	fflush(stdin);
	scanf("%s",userName);
	printf("Introduzca contrasena:\n");
	fflush(stdin);
	scanf("%s",password);
	for(i=0;i<numUsuario;i++){
		if(strcmp(userName,u[i].nombreUsuario)==0 && strcmp(password,u[i].contrasena)==0){
		        igual=1;
		        break;
		}else{
			igual=0;
		}
	}
        if(igual==0){
		printf("Usuario o contrasena son incorrectos.\n");
	}else{
		printf("Usuario valido\n");
	}
}while(igual==0);
break;

En la segunda opción del menú inicial se registra al usuario, volvemos a usar la instrucción aumfichero= fopen("datosUsuarios.txt","r") que abre el fichero datosUsuarios.txt para comprobar que exista el fichero datosUsuarios.txt; si es cierto que existe la función, el programa continuará para usar la instrucción aumfichero= fopen("datosUsuarios.txt","w"). Su utilidad es guardar el usuario nuevo en el archivo datosUsuarios.txt. En caso de no haber problemas, se añadirán los datos al vector estructura struct usuario (nombreUsuario[200] y contrasena[200]) y después quedará todo guardado en el fichero.

aumfichero= fopen("datosUsuarios.txt","r");
if(aumfichero==NULL){
       printf("No se ha podido encontrar el fichero\n");
       return 0;
}
i=0;
while(fscanf(aumfichero,"%s %s",u[i].nombreUsuario ,u[i].contrasena)!=EOF){
	numUsuario++;
	i++;
}
printf("Hay %d usuarios registrados\n",numUsuario);
fclose(aumfichero);
printf("Introduzca  nombre de usuario:\n");
fflush(stdin);
scanf("%s",u[numUsuario].nombreUsuario);
printf("Introduzca contrasena:\n");
fflush(stdin);
scanf("%s",u[numUsuario].contrasena);
aumfichero= fopen("datosUsuarios.txt","w");
fprintf(aumfichero,"%s %s",u[numUsuario].nombreUsuario,u[numUsuario].contrasena);
fclose(aumfichero);
break;

La tercera opción del menú inicial son las instrucciones, y mediante un printf se imprimirán las instrucciones en pantalla, a continuación con un bucle do-while, se podrá leer el submenú donde se puede elegir entre recibir más información (opciones a, b) o salir de este submenú (opción c), para conseguirlo se ha usado un condicional else if introducido dentro del bucle anteriormente mencionado.

printf("En este juego deberas responder a las preguntas que se te formulen, apostando tu dinero en la(s) respuesta(s) que creas correctas. Tu objetivo es terminar el juego con la mayor cantidad de dinero posible.\n");					
do{				
	printf("Para mas informacion pulse:\n");
	printf("-----------------------\n");
	printf("a-Tipos de preguntas\n");
	printf("b-Sobre el dinero\n");
	printf("c-Salir de este menu\n");
	printf("-----------------------\n");
	fflush(stdin);
	scanf("%c",&info);	
		if(info=='a'){
			printf("TIPOS DE PREGUNTAS\n");
			printf("Se te propondran preguntas sobre temas aleatorios\n");
		}else if(info=='b'){
			printf("SOBRE EL DINERO\n");
			printf("El dinero con el que se juega NO es dinero real.\nEl usuario tras cada pregunta podra ver la cantidad de dinero que le queda\nLa suma de dinero apostado debe ser exactamente igual a la que el usuario tiene.\nEl millon de euros con el que el usuario juega se divide en mil fajos de mil euros indivisibles.\n");
		}else if(info=='c'){
			break; 
		}else{
			printf("Opcion no disponible\n");
		}							
}while(info!='c');				
break;

La cuarta opción de menú inicial imprimirá “¡Nos vemos otro dia!” y acabará la ejecución del programa.

case 'd':printf("¡Nos vemos otro dia!");
break;	

Si el usuario ha tecleado la opción 'a' o 'b' en el menú inicial, un condicional del tipo if, será el encargado de iniciar el juego de las preguntas.

Cada pregunta se activará con la función imprimirPregunta (i,preguntai.pregunta, preguntai.respuestaA, preguntai.respuestaB, preguntai.respuestaC), para evitar repetir continuamente un largo código y tenerlo de manera más resumida. En cada pregunta se pedirá al jugador que meta por teclado las cantidades de dinero que pretende apostar en cada una de las posibles respuestas; estas apuestas quedarán registradas en una estructura struct apuestas apuestaPreguntai. Se guardará sólo el dinero apostado en la respuesta correcta, el resto se perderá. Se avisará al usuario del dinero que le queda después de cada pregunta para que sea consciente.

imprimirPregunta (1,pregunta1.pregunta, pregunta1.respuestaA, pregunta1.respuestaB, pregunta1.respuestaC);
printf("Tienes %d euros\n", dinero);
do {
	printf("¿Cuanto apuestas por la opcion A? (Tiene que ser divisible por 1000)\n");
	do {
		scanf("%d", &apuestaPregunta1.apuestaA);
	} while (apuestaPregunta1.apuestaA % 1000 != 0);
        printf("¿Cuanto apuestas por la opcion B? (Tiene que ser divisible por 1000)\n");
	do {
		scanf("%d", &apuestaPregunta1.apuestaB);
	} while (apuestaPregunta1.apuestaB % 1000 != 0);
	printf("¿Cuanto apuestas por la opcion C? (Tiene que ser divisible por 1000)\n");
	do {
		scanf("%d", &apuestaPregunta1.apuestaC);
	} while (apuestaPregunta1.apuestaC % 1000 != 0);
} while (apuestaPregunta1.apuestaA + apuestaPregunta1.apuestaB + apuestaPregunta1.apuestaC != dinero);
dinero= apuestaPregunta1.apuestaC;
if (dinero!=0)  {
	printf("La opcion correcta es la C. Te quedan %d euros\n", dinero);	

**3.- Diagrama de flujo**

![](https://github.com/aigora/twIQ_2021-atrapaunmillon/blob/master/images/diagrama%20atrapa%20un%20millon.png)	
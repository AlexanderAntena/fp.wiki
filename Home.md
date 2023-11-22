/*Ejercicio 5.
Implementamos una funcion que elimina los elementos repetidos de un vector .
ENTRADA: un vector y su util
SALIDA: el nuevo vector y su respectivo util*/

#include <stdio.h>
#define DIM_V 20

void elimina(int vector[], int *util_v, int posicion);

void elimina_repetidos(int vector[], int *util_v);

void LecturaVectorInt(int vector[], int util_v);

int LeerComponentes();

void ImprimeComponentes(int vector[], int util_v);

int main(){
   /*Definicion de variables*/
   int vector[DIM_V], util_v;
   /*Entrada de datos*/
   util_v = LeerComponentes();
   LecturaVectorInt(vector, util_v);
   /*Calculos*/
   elimina_repetidos(vector, &util_v);
   /*Salida de datos*/
   ImprimeComponentes(vector, util_v);

}
int LeerComponentes(){
   int numero_componentes;

   printf("Introduce el numero de componentes del vector: ");
   scanf("%d", &numero_componentes);
   printf("\n");

   return numero_componentes;
}
void LecturaVectorInt(int vector[], int util_v){
   int i;

   for (i = 0; i < util_v; i++){
      printf("Introduce el elemento numero %d del vector: ", i+1);
      scanf("%d", &vector[i]);
   }
}
void ImprimeComponentes(int vector[], int util_v){
   int i;

   printf("\n");
   for (i = 0; i < util_v; i++)
      printf("%d ", vector[i]);
}
void elimina_repetidos(int vector[], int *util_v){
   int i, j;

   for (i = 0; i < (*util_v); i++){
      j = i+1;
      while (j < (*util_v)){
         if(vector[i] == vector[j]){
            elimina(vector, &(*util_v), j);
            j--;
         }
         j++;
      }
   }
}
void elimina(int vector[], int *util_v, int posicion){
   int i;
   (*util_v)--;

   for (i = posicion; i < (*util_v); i++)
      vector[i] = vector[i+1];

}

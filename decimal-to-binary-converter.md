#include<stdio.h>

int powe(int i,int j,int k);
int mostpowe(int n);

int main(){
	int result=1;
	//printf("%d\n",powe(2,3,1));
	int num;
	printf("%s","Enter number :");
	scanf("%d",&num);
	
	int me=mostpowe(num);//most power of exponent
	
	int i;
	for(i=me;me==0;i--){
		int p=powe(2,i,result);
		if(num>=p){printf("%d",1);num-=p;}

		else{printf("%d",0);}	
	}

	

	

}










int powe(int p,int d,int result){

	while(d!=0){
	result*=p;
	--d;
	}
printf("*%d*",result);
	return result;
}

int mostpowe(int num){
int pow=1;
int d=0;
while(num>=pow){
pow=powe(2,d++,pow);
}
printf("%d is max exponent",d);

return d;
}
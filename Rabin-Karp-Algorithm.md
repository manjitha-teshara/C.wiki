#include<stdio.h>
#include<string.h>

#define d 256 
void search(char pat[],char txt[],int q);
int power(int ex,int base);

int main(){

	printf("%d cheak power function",power(4,2));
	search("ela","ela kollek manji",3);
}


//q is prime number
void search(char pat[],char txt[],int q){
	

	int n=strlen(txt);
	int m=strlen(pat);
	
	int i,j;

	int p=0;//hash value for pattern
	int t=0;//hash vlue for text
	
	int h=1;//what is h?
		// The value of h would be "pow(d, M-1)%q"

	//d is the number of charecters in input alphabet

	for(i=0;i<m-1;i++)//h=1 if we use q=3
		h=(h*d)%q;

	for(i=0;i<m;i++){

		p=p+pat[i]*power(i,d);
		t=t+txt[i]*power(i,d);
	
	}

	for(i=0;i<=n-m;i++){
		
		if(p==t){
			//cheak for charecter by charecter
			for(j=0;j<m;j++){
				if(txt[i+j]!=pat[j]){break;}
			}
			if(j==m){printf("Pattern found at index %d \n",i);}
		}

		else{

			p=(p-pat[i])%q+(pat[m-i]*power(m-1,d));
			t=(t-txt[i])%q+(txt[m-i]*power(m-1,d));
		}
	}
	
	

}

int power(int ex,int base){

	int result=1;

	while(ex){

		result*=base;
		ex--;
	}

	return result;

}



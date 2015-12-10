What is the exact output of the following program?

```
#include <stdio.h>
struct Fish{
  int colour_[10];
  int eyes_;
};

void makeFish(int data[],int eyes, struct Fish* f){
  int i;
  for(i=0;i<eyes;i++){
    f->colour_[i]=data[i];
  }
  f->eyes_=eyes;
}
void display(struct Fish* f){
  int i;
  for(i=0;i<f->eyes_;i++){
    printf("%d ",f->colour_[i]);
  }
  printf("\n");
} 
void swim(struct Fish* f){
  int i;
  int tmp=f->colour_[0];
  for(i=0;i<f->eyes_-1;i++){
    f->colour_[i]=f->colour_[i+1];
  }
  f->colour_[f->eyes_-1] = tmp;
}

int main(void){
    int data[5]={6,3,4,1,2}; 

    struct Fish guppy;
    int i;

    makeFish(data,5,&guppy);
    display(&guppy);
    for(i=0;i<3;i++){
      swim(&guppy);
      display(&guppy);
    }
}
```
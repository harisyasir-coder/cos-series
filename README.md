# cos-series
this is C++ program to print the answer of cos series
#include <bits/stdc++.h>
using namespace std;
long long int factorial(int num){
    long long int fact = 1;
    int i;
    for(i=1;i<=num;i++)
     fact = fact * i;
    return fact;
}
int main(){
    int n{},x{},i{},first{},second{-2};
    double result{};
    cout << "Enter value of x: ";
    cin >> x;
    cout << "Enter number of terms: ";
    cin >> n;
     for (i =1;i<=n;i++){
        first=second+2;
        second=first+2;
       result=result+(pow(x,first)/factorial(first)-pow(x,second)/factorial(second));
    }
    cout << "Result = " << result;

}

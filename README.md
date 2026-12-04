задание 1
#include <iostream>

int main() {
    int num , delta;
    std::cin >> num >> delta;

    int& service = num ;
    const int& display = num ;

    service += delta ;

    std::cout << num << " " << display << '\n'; 
    return 0;

}
задание 3 
#include <iostream>
 
void swap_batteries(int& left, int& right) {
	int tmp = left;
	left = right;
	right = tmp;
}
int main() {
	int left, right;
	std::cin >> left >> right;

	swap_batteries(left, right);

	std::cout << left << " " << right << '\n';
	return 0;
 }







//проверочная 2 
// задание 1
//#include <iostream>

//int main(){
    //int light;
    //int delta;
    //std::cin >> light >> delta;

    //int& control = light;
    //const int& display = light;

    //std::cout << light <<' '<< display << std::endl; 

    //control += delta;

    //std::cout << light <<' '<< display << std::endl; 
    //return 0;
//}
//задание 2 
//#include <iostream>

//void splitCharge(int total, int& first, int& second){
    //first = total / 2;
    //second = total - first;
//}

//int main(){
    //int total;
    //std::cin >> total;

    //int first = 0;
    //int secondt = 0;

    //splitCharge(total, first, secondt);

    //std::cout << total << ' ' << first << ' ' << secondt << std::endl;
  //  return 0;

//}
//задание 3
//#include <iostream>

//int main(){
    //int a, b, mode, delta;
    //std::cin >> a >> b >> mode >> delta;

    //int* p = nullptr;
    
    //if(mode == 1) {
       // p = &a;
    //} else if ( mode == 2){
       // p = &b;
    //}

    //if (p != nullptr) {
        //*p += delta;
    //} else {
       // std::cout<<"invalid"<<std::endl;
    //}
    //std::cout<< a << ' ' << b <<std::endl;
    //return 0;
//}
//задание 4 
//#include <iostream>

//int main(){
    //int a, b, delta;
    //std::cin >> a >> b >> delta;
    
    //const int limit = 100;

    //const int* reader = &a;
    //int* const fixed = &a;
    //const int* const locked = &limit;

    //*fixed += delta;
    //std::cout << *reader << ' ' << *locked <<std::endl;

    //reader = &b;
    //std::cout << *reader << ' ' << *fixed <<std::endl;
    //return 0;
//}
//задание 5
#include <iostream>

int main(){
    int readings[5];
    for (int i = 0 ; i < 5 ; ++i){
        std::cin >> readings[i];

    }

    int pos, value;
    std::cin >> pos >> value;

    int* p = readings;
    if(pos >= 1 && pos >=5){
        p = &readings[pos -1];
        *p = value;
        return 0;
    }
}
//задание 6

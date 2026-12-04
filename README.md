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

#include<iostream>
using namespace std;

int add(int, int);
int sub(int, int);
int mul(int, int);
int Division(int, int);
int power(int, int);

int main()
{
    int num1, num2, choice;

    cout << "1. Addition" << endl;
    cout << "2. Subtraction" << endl;
    cout << "3. Multiplication" << endl;
    cout << "4. Division" << endl;
    cout << "5. Power" << endl;

    cout << "Enter your choice: ";
    cin >> choice;

    cout << "Enter first number: ";
    cin >> num1;

    cout << "Enter second number: ";
    cin >> num2;

    if(choice == 1)
    {
        add(num1, num2);
    }
    else if(choice == 2)
    {
        sub(num1, num2);
    }
    else if(choice == 3)
    {
        mul(num1, num2);
    }
    else if(choice == 4)
    {
        Division(num1, num2);
    }
    else if(choice == 5)
    {
        power(num1, num2);
    }
    else
    {
        cout << "Invalid choice!" << endl;
    }

    cout << "\nName: Yasir Ahmed" << endl;

    return 0;
}

int add(int a, int b)
{
    int result = a + b;
    cout << "Addition = " << result << endl;
    return result;
}

int sub(int a, int b)
{
    int result = a - b;
    cout << "Subtraction = " << result << endl;
    return result;
}

int mul(int a, int b)
{
    int result = a * b;
    cout << "Multiplication = " << result << endl;
    return result;
}

int Division(int a, int b)
{
    if(b == 0)
    {
        cout << "Division by zero is not allowed!" << endl;
        return 0;
    }

    int result = a / b;
    cout << "Division = " << result << endl;
    return result;
}

int power(int a, int b)
{
    int result = 1;

    for(int i = 1; i <= b; i++)
    {
        result = result * a;
    }

    cout << "Power = " << result << endl;
    return result;
}
# github
assignment 3
#include<iostream>
#include<cstring>
using namespace std;

bool palindrome(char* word, int length) {

    bool pal = false;
    for (int i = 0; i < length; i++) {
        if (word[i] == word[length-1-i]) {
            pal = true;
        }
        else
        {
            return false;
        }
    }
    return pal;

}

int main() {
    int n;

    do{

        cout << "do you want to check palindrome? " << endl;
    cout << "enter 1 for yes " << endl;
    cout << "enter 2 or press 'esc' to escape" << endl;
    cin >> n;
    if (n == 1) {

        string input;
        cout << "Enter a word: ";
        cin >> input;

        int len = input.length();
        char* word = new char[len + 1];


        for (int i = 0; i < len; ++i) {
            word[i] = input[i];
        }
        word[len] = '\0';

        bool pal = palindrome(word, len);
        if (pal == true) {
            cout << "it is palindrome " << endl;

        }
        else {
            cout << "its not palindrome " << endl;
        }


        delete[] word;
        
    }
    else if (n == 2) {
        cout << "exiting program!!" << endl;

    }
    else{
        cout << "choice is invalid" << endl;

    }


    } while (n != 2);
        return 0;
}

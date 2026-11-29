Basically today i try to create the menu of "Focus Guard" At first create a folder() in my pc.
Then create a menu, using basic Cpp.
Then Run the code and get the expected output. 
Code: 

#include <iostream>
using namespace std;

int main()
{
    int choice;

    do
    {
        cout << "==================================" << endl;
        cout << "       FOCUSGUARD SYSTEM" << endl;
        cout << "==================================" << endl;

        cout << "1. Manage Applications" << endl;
        cout << "2. View Activity History" << endl;
        cout << "3. App Switching History" << endl;
        cout << "4. Distraction Events" << endl;
        cout << "5. Start Focus Session" << endl;
        cout << "6. View Activity Report" << endl;
        cout << "0. Exit" << endl;

        cout << "==================================" << endl;
        cout << "Enter your choice: ";
        cin >> choice;

        switch(choice)
        {
            case 1:
                cout << "Manage Applications Selected" << endl;
                break;

            case 2:
                cout << "Activity History Selected" << endl;
                break;

            case 3:
                cout << "App Switching History Selected" << endl;
                break;

            case 4:
                cout << "Distraction Events Selected" << endl;
                break;

            case 5:
                cout << "Focus Session Selected" << endl;
                break;

            case 6:
                cout << "Activity Report Selected" << endl;
                break;

            case 0:
                cout << "Exit from FocusGuard..." << endl;
                break;

            default:
                cout << "Invalid Choice!" << endl;
        }

    }
    while(choice != 0);

    return 0;
}

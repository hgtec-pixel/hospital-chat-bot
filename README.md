# hospital-chat-bot
assisting patients 
#include <iostream>
#include <string>
#include <vector>
#include <cstdlib>
#include <ctime>

using namespace std;

class HospitalChatBot {
private:
    static int userCount;

    vector<string> doctors = {
        "Jeonghan", "DK", "Mingyu", "Wonwoo", "Woozi", "Joshua", "Minghao"
    };
    string hotline = "(049) 123 4567";
    string address = "512 Conor Ave. Medical Hospital";
    bool online = false;

    void showGreeting() {
        cout << "====================================" << endl;
        cout << " Welcome to Conor Ave. Medical Hospital " << endl;
        cout << "====================================" << endl;
        cout << "You are chatting with your hospital assistant.\n" << endl;
        userCount++;
    }

    void mainMenu() {
        cout << "\n---- MAIN MENU ----" << endl;
        cout << "1. Book Appointment" << endl;
        cout << "2. Ask Hospital Info" << endl;
        cout << "3. See Doctors List" << endl;
        cout << "4. Hospital Hotline" << endl;
        cout << "5. Hospital Location" << endl;
        cout << "6. Check Online Service" << endl;
        cout << "7. Exit" << endl;
        cout << "Please enter your choice: ";
    }

    void bookAppointment() {
        string name, doctor;
        int doctorChoice, time;
        cout << "\nBooking an appointment. Please enter your name: ";
        getline(cin, name);

        cout << "Choose your doctor:\n";
        for (size_t i = 0; i < doctors.size(); i++) {
            cout << i + 1 << ". Dr. " << doctors[i] << endl;
        }
        cout << "Enter doctor number: ";
        cin >> doctorChoice;
        cin.ignore();
        if (doctorChoice < 1 || doctorChoice > (int)doctors.size()) {
            cout << "Invalid doctor selection.\n";
            return;
        }
        doctor = doctors[doctorChoice - 1];

        cout << "Preferred appointment time (hour, 9-17): ";
        cin >> time;
        cin.ignore();
        if (time < 9 || time > 17) {
            cout << "Time not in hospital hours.\n";
            return;
        }

        cout << "\nAppointment booked!" << endl;
        cout << "Patient: " << name << endl;
        cout << "Doctor: Dr. " << doctor << endl;
        cout << "Time: " << time << ":00" << endl;
        cout << "Location: " << address << endl;
        cout << "For questions, call " << hotline << endl;
    }

    void hospitalInfo() {
        cout << "\nHow can I help you? Here are some common questions:" << endl;
        cout << "a) What are the visiting hours?" << endl;
        cout << "b) Are walk-ins allowed?" << endl;
        cout << "c) Do you offer COVID-19 testing?" << endl;
        cout << "d) What insurance is accepted?" << endl;
        cout << "e) Return to Main Menu" << endl;
        cout << "Enter your question letter: ";
        char q;
        cin >> q;
        cin.ignore();
        switch (q) {
            case 'a':
                cout << "Visiting hours: 10:00 - 18:00 daily.\n";
                break;
            case 'b':
                cout << "Walk-ins are welcome, but appointments are preferred.\n";
                break;
            case 'c':
                cout << "Yes, COVID-19 testing is available on weekdays.\n";
                break;
            case 'd':
                cout << "We accept most major insurance providers. Ask reception for details.\n";
                break;
            default:
                cout << "Returning to main menu.\n"; 
        }
    }

    void doctorsList() {
        cout << "\nOur medical staff today:\n";
        for (string doc : doctors) {
            cout << "- Dr. " << doc << endl;
        }
    }

    void hotlineDisplay() {
        cout << "\nHospital hotline: " << hotline << endl;
    }

    void locationDisplay() {
        cout << "\nHospital is located at: " << address << endl;
    }

    void onlineCheck() {
        cout << "\nChecking online services...\n";
        // Simulate check (in real program, could use actual HTTP/ping)
        srand(time(0));
        online = rand() % 2;
        if (online) {
            cout << "You are ONLINE! Internet services available.\n";
        } else {
            cout << "No internet detected. Offline mode activated.\n";
        }
    }

public:
    void run() {
        showGreeting();
        bool running = true;
        while (running) {
            mainMenu();
            int choice;
            cin >> choice;
            cin.ignore();  // Clear input buffer
            switch (choice) {
                case 1:
                    cout << "\n*Staff: You wish to book an appointment? Let me assist you." << endl;
                    bookAppointment();
                    break;
                case 2:
                    cout << "\n*Staff: How may I help with hospital info?" << endl;
                    hospitalInfo();
                    break;
                case 3:
                    cout << "\n*Staff: Here is our doctors list." << endl;
                    doctorsList();
                    break;
                case 4:
                    cout << "\n*Staff: Here is our hotline." << endl;
                    hotlineDisplay();
                    break;
                case 5:
                    cout << "\n*Staff: Here is how you can find us." << endl;
                    locationDisplay();
                    break;
                case 6:
                    onlineCheck();
                    break;
                case 7:
                    cout << "\nThank you for using our hospital chat bot. Get well soon!" << endl;
                    running = false;
                    break;
                default:
                    cout << "Invalid choice. Please try again.\n";
            }
        }
        cout << "Number of users served till now: " << userCount << endl;
    }
};
int HospitalChatBot::userCount = 0;

// Main routine
int main() {
    HospitalChatBot chatbot;
    chatbot.run();
    return 0;
}

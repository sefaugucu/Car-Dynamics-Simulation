# Car-Dynamics-Simulation
This project is a C ++ program that simulates a vehicle's motion and return behavior in a 2D environment. The program calculates the basic movements of the vehicle such as acceleration, braking, right and left return according to realistic physics rules.
#include <iostream>
#include <fstream>
#include <cmath>

using namespace std;

struct Vehicle {
    double mass;          // kg
    double engineForce;   // N (motor gücü)
    double brakeForce;    // N (fren gücü)
    double dragCoeff;     // hava direnci katsayısı
    double friction;      // sürtünme katsayısı
    double velocity;      // m/s
    double position;      // m
};

double calculateDrag(double velocity, double dragCoeff) {
    double airDensity = 1.225; // kg/m³ (deniz seviyesinde)
    double frontalArea = 2.2;  // m² (aracın önden görünümü)
    return 0.5 * airDensity * dragCoeff * frontalArea * velocity * velocity;
}

int main() {
    Vehicle car = { 1200.0, 4000.0, 8000.0, 0.32, 0.015, 0.0, 0.0 };
    double timeStep = 0.1; // saniye
    double totalTime = 10.0; // toplam süre
    double time = 0.0;

    ofstream file("car_simulation.csv");
    file << "time,velocity,position,acceleration\n";

    while (time <= totalTime) {
        double throttle = (time < 5.0) ? 1.0 : 0.0; // ilk 5 saniye gaz ver
        double brake = (time >= 5.0) ? 1.0 : 0.0;   // 5. saniyeden sonra fren

        // Kuvvetler
        double drag = calculateDrag(car.velocity, car.dragCoeff);
        double rollingResistance = car.friction * car.mass * 9.81;
        double netForce = throttle * car.engineForce
            - brake * car.brakeForce
            - drag
            - rollingResistance;

        // İvme ve hareket
        double acceleration = netForce / car.mass;
        car.velocity += acceleration * timeStep;
        if (car.velocity < 0) car.velocity = 0; // geri gitmesin
        car.position += car.velocity * timeStep;

        // CSV'ye yaz
        file << time << "," << car.velocity << "," << car.position << "," << acceleration << "\n";

        // Zamanı güncelle
        time += timeStep;
    }

    file.close();
    cout << "Simülasyon tamamlandı. car_simulation.csv dosyası oluşturuldu." << endl;
    return 0;
}



#include <iostream>
#include <fstream>
#include <cmath>

using namespace std;

struct Vehicle {
    double mass;           // kg
    double engineForce;    // N
    double brakeForce;     // N
    double dragCoeff;      // hava direnci katsayısı
    double friction;       // sürtünme katsayısı
    double velocity;       // m/s
    double x;              // konum X (m)
    double y;              // konum Y (m)
    double heading;        // yön açısı (radyan)
    double wheelBase;      // tekerlekler arası mesafe (m)
};

double calculateDrag(double velocity, double dragCoeff) {
    double airDensity = 1.225; // kg/m³
    double frontalArea = 2.2;  // m²
    return 0.5 * airDensity * dragCoeff * frontalArea * velocity * velocity;
}

int main() {
    Vehicle car = { 1200.0, 4000.0, 8000.0, 0.32, 0.015, 0.0, 0.0, 0.0, 0.0, 2.5 };
    double timeStep = 0.1; // saniye
    double totalTime = 10.0;
    double time = 0.0;

    // Direksiyon açısı (radyan) - pozitif sağa, negatif sola
    double steeringAngle = 0.0;

    ofstream file("car_turn_simulation.csv");
    file << "time,x,y,velocity,heading,acceleration\n";

    while (time <= totalTime) {
        // Basit kontrol: 0-3 sn düz, 3-6 sn sağa dön, 6-10 sn sola dön
        if (time >= 3.0 && time < 6.0) steeringAngle = 0.3;   // ~17°
        else if (time >= 6.0) steeringAngle = -0.3;           // ~-17°
        else steeringAngle = 0.0;

        // Gaz / fren kontrolü
        double throttle = (time < 8.0) ? 1.0 : 0.0;
        double brake = (time >= 8.0) ? 1.0 : 0.0;

        // Fizik hesapları
        double drag = calculateDrag(car.velocity, car.dragCoeff);
        double rollingResistance = car.friction * car.mass * 9.81;
        double netForce = throttle * car.engineForce
            - brake * car.brakeForce
            - drag
            - rollingResistance;

        double acceleration = netForce / car.mass;

        // Hız ve yön güncelleme
        car.velocity += acceleration * timeStep;
        if (car.velocity < 0) car.velocity = 0;

        // Heading değişimi (Bicycle Model)
        car.heading += (car.velocity / car.wheelBase) * tan(steeringAngle) * timeStep;

        // X, Y pozisyonu güncelleme
        car.x += car.velocity * cos(car.heading) * timeStep;
        car.y += car.velocity * sin(car.heading) * timeStep;

        // CSV'ye yaz
        file << time << "," << car.x << "," << car.y << ","
            << car.velocity << "," << car.heading << "," << acceleration << "\n";

        // Konsola bilgi
        cout << "t=" << time
            << "s  Pos=(" << car.x << ", " << car.y << ")"
            << "  Speed=" << car.velocity * 3.6 << " km/h"
            << "  Heading=" << car.heading * 180 / M_PI << " deg" << endl;

        time += timeStep;
    }

    file.close();
    cout << "Simülasyon tamamlandı: car_turn_simulation.csv" << endl;
    return 0;
}


#include <iostream>
#include <cmath>

using namespace std;

struct Vehicle {
    double mass;
    double engineForce;
    double brakeForce;
    double dragCoeff;    // Cd
    double frontalArea;  // m²
    double friction;     // sürtünme katsayısı
    double velocity;
    double x, y;
    double heading;      // rad
    double steeringAngle;// rad
    double wheelBase;    // m
};

double calculateDrag(double v, double Cd, double A) {
    double airDensity = 1.225; // kg/m³
    return 0.5 * airDensity * Cd * A * v * v;
}

double calculateRollingResistance(double friction, double mass) {
    return friction * mass * 9.81;
}

void updateVehicle(Vehicle& car, double dt) {
    double drag = calculateDrag(car.velocity, car.dragCoeff, car.frontalArea);
    double rollingResistance = calculateRollingResistance(car.friction, car.mass);

    double totalForce = car.engineForce - drag - rollingResistance;

    if (car.brakeForce > 0)
        totalForce -= car.brakeForce;

    double acceleration = totalForce / car.mass;
    car.velocity += acceleration * dt;
    if (car.velocity < 0) car.velocity = 0;

    // Bisiklet modeli ile dönüş
    car.heading += (car.velocity / car.wheelBase) * tan(car.steeringAngle) * dt;

    // Konum güncelleme
    car.x += car.velocity * cos(car.heading) * dt;
    car.y += car.velocity * sin(car.heading) * dt;
}

int main() {
    Vehicle car = { 1500, 0, 0, 0.32, 2.2, 0.015, 0, 0, 0, 0, 0, 2.5 };

    double dt = 0.016; // 60 FPS

    for (int i = 0; i < 500; i++) {
        if (i < 100) { car.engineForce = 5000; }
        else if (i < 200) { car.engineForce = 0; car.steeringAngle = 0.2; }
        else if (i < 300) { car.engineForce = 5000; car.steeringAngle = -0.2; }
        else { car.engineForce = 0; car.brakeForce = 10000; }

        updateVehicle(car, dt);

        cout << "Step: " << i
            << " | Pos: (" << car.x << ", " << car.y << ")"
            << " | Speed: " << car.velocity * 3.6 << " km/h"
            << " | Heading: " << car.heading * 180 / M_PI << " deg"
            << endl;
    }

    return 0;
}


#include <iostream>
#include <cmath>
#include <conio.h> // _kbhit() ve _getch() için (Windows özel)
#include <chrono>
#include <thread>

using namespace std;

struct Vehicle {
    double mass;
    double engineForce;
    double brakeForce;
    double dragCoeff;    // Cd
    double frontalArea;  // m²
    double friction;     // sürtünme katsayısı
    double velocity;
    double x, y;
    double heading;      // rad
    double steeringAngle;// rad
    double wheelBase;    // m
};

double calculateDrag(double v, double Cd, double A) {
    double airDensity = 1.225; // kg/m³
    return 0.5 * airDensity * Cd * A * v * v;
}

double calculateRollingResistance(double friction, double mass) {
    return friction * mass * 9.81;
}

void updateVehicle(Vehicle& car, double dt) {
    double drag = calculateDrag(car.velocity, car.dragCoeff, car.frontalArea);
    double rollingResistance = calculateRollingResistance(car.friction, car.mass);

    double totalForce = car.engineForce - drag - rollingResistance;
    if (car.brakeForce > 0) totalForce -= car.brakeForce;

    double acceleration = totalForce / car.mass;
    car.velocity += acceleration * dt;
    if (car.velocity < 0) car.velocity = 0;

    // Bisiklet modeli ile dönüş
    car.heading += (car.velocity / car.wheelBase) * tan(car.steeringAngle) * dt;

    // Konum güncelleme
    car.x += car.velocity * cos(car.heading) * dt;
    car.y += car.velocity * sin(car.heading) * dt;
}

int main() {
    Vehicle car = { 1500, 0, 0, 0.32, 2.2, 0.015, 0, 0, 0, 0, 0, 2.5 };
    double dt = 0.05; // 20 FPS

    cout << "Kontroller: W = Gaz, S = Fren, A = Sola Don, D = Saga Don, Q = Cikis\n";

    bool running = true;
    while (running) {
        // Klavye girdisi kontrolü
        if (_kbhit()) {
            char key = _getch();
            if (key == 'w' || key == 'W') {
                car.engineForce = 5000;
                car.brakeForce = 0;
            }
            else if (key == 's' || key == 'S') {
                car.engineForce = 0;
                car.brakeForce = 8000;
            }
            else if (key == 'a' || key == 'A') {
                car.steeringAngle = -0.3; // sola dön
            }
            else if (key == 'd' || key == 'D') {
                car.steeringAngle = 0.3;  // sağa dön
            }
            else if (key == 'q' || key == 'Q') {
                running = false;
            }
        }
        else {
            // Tuşa basılmazsa fren yok, direksiyon sıfırlanır
            car.engineForce = 0;
            car.brakeForce = 0;
            car.steeringAngle = 0;
        }

        // Araç durumunu güncelle
        updateVehicle(car, dt);

        // Konsola bilgi yaz
        cout << "Pos=(" << car.x << ", " << car.y << ") "
            << "Speed=" << car.velocity * 3.6 << " km/h "
            << "Heading=" << car.heading * 180 / M_PI << " deg" << "       \r";
        cout.flush();

        // Bekleme (FPS kontrol)
        this_thread::sleep_for(chrono::milliseconds(int(dt * 1000)));
    }

    cout << "\nSimulasyon sonlandi.\n";
    return 0;
}



#include <iostream>
#include <cmath>
#include <chrono>
#include <thread>
#include <conio.h> // Klavye girişlerini almak için (Windows)

using namespace std;

// Araç için fiziksel ve durumsal verileri tutan struct
struct Vehicle {
    double mass;
    double engineForce;
    double brakeForce;
    double dragCoeff;
    double friction;
    double velocity;
    double x;
    double y;
    double heading; // Radyan cinsinden yön açısı
    double steeringAngle; // Radyan cinsinden direksiyon açısı
};

// Aracın direksiyon hareketini ve hızını güncelleyen fonksiyon
void updateVehicle(Vehicle& car, double deltaTime) {
    // ... (Kodun bu kısmı aynı kalabilir)
    double totalForce = car.engineForce - car.brakeForce - (car.dragCoeff * car.velocity * car.velocity) - car.friction;
    double acceleration = totalForce / car.mass;
    car.velocity += acceleration * deltaTime;
    car.x += car.velocity * cos(car.heading) * deltaTime;
    car.y += car.velocity * sin(car.heading) * deltaTime;
    car.heading += (car.velocity / 2.5) * sin(car.steeringAngle) * deltaTime;
}

int main() {
    Vehicle car;
    car.mass = 1500;
    car.engineForce = 0;
    car.brakeForce = 0;
    car.dragCoeff = 0.5;
    car.friction = 0.5;
    car.velocity = 0;
    car.x = 0;
    car.y = 0;
    car.heading = 0;
    car.steeringAngle = 0;

    double deltaTime = 0.05; // Her simülasyon adımı 50 ms (yaklaşık 20 FPS)

    cout << "Kontroller: W = Gaz, S = Fren, A = Sola Don, D = Saga Don" << endl;
    cout << "Cikis icin 'q' tusuna basin." << endl;

    bool running = true;
    while (running) {
        // Klavyeden bir tuşa basılıp basılmadığını kontrol et
        if (_kbhit()) {
            char key = _getch(); // Basılan tuşu al

            // Tuş kontrolü
            if (key == 'w' || key == 'W') {
                car.engineForce = 5000;
                car.brakeForce = 0;
            }
            else if (key == 's' || key == 'S') {
                car.engineForce = 0;
                car.brakeForce = 10000;
            }
            else if (key == 'a' || key == 'A') {
                car.steeringAngle = -0.2; // Sola dön
            }
            else if (key == 'd' || key == 'D') {
                car.steeringAngle = 0.2; // Sağa dön
            }
            else if (key == 'q' || key == 'Q') {
                running = false; // Döngüyü sonlandır
            }
        }
        else {
            // Hiçbir tuşa basılmadıysa motoru ve freni sıfırla
            car.engineForce = 0;
            car.brakeForce = 0;
            car.steeringAngle = 0; // Direksiyonu düzle
        }

        updateVehicle(car, deltaTime);

        // Konsolu temizle ve yeni verileri yazdır
        system("cls"); // Windows için konsolu temizle
        cout << "Kontroller: W=Gaz, S=Fren, A=Sola, D=Saga. Cikis icin 'q' tusuna basin." << endl;
        cout << "----------------------------------------------------------------------" << endl;
        cout << "Pos: (" << car.x << ", " << car.y << ")" << endl;
        cout << "Speed: " << car.velocity * 3.6 << " km/h" << endl; // m/s'yi km/h'ye çevir
        cout << "Heading: " << car.heading * 180 / 3.14159 << " deg" << endl;

        // Simülasyon hızını ayarlamak için gecikme
        this_thread::sleep_for(chrono::milliseconds(50));
    }

    return 0;
}cout << "\nSimülasyon bitti. Bir tuşa basarak çıkın...";
cin.get();  // Kullanıcı bir tuşa basana kadar bekler

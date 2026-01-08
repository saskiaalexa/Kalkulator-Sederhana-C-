#include <iostream>
using namespace std;

int main() {
	string namaLogin, password;
	string namaBenar = "Saskia";
	string passwordBenar = "FGHYT";
	
	cout << "===== LOGIN PROGRAM =====" << endl;
	cout <<"Masukkan Nama		: ";
	cin >> namaLogin;
	cout << "Masukkan Password : ";
	cin >> password;
	
	if (namaLogin == namaBenar && password == passwordBenar) {
		cout << "\nLogin BERHASIL!" << endl;
		cout << "SELAMAT DATANG," <<namaBenar << endl;
		
		int pilihan;
		float a, b, hasil;
		
		cout <<"\n===== KALKULATOR SEDERHANA =====" << endl;
		cout << "1. Penjumlahan (+)" << endl;
		cout << "2. Pengurangan (-)" << endl;
		cout << "3. Perkalian (*)" << endl;
		cout << "4. Pembagian (/))" << endl;
		cout << "Pilih operasi (1-4): ";
		cin >> pilihan;
		
		cout <<"Masukkan angka pertama : ";
		cin >> a;
		cout <<"Masukkan angka kedua : ";
		cin >> b;
		
		switch (pilihan) {
			case 1:
				hasil = a+b;
				cout << "Hasil = " << hasil;
				break;
			case 2:
				hasil = a-b;
				cout << "Hasil = " << hasil;
				break;
			case 3:
				hasil = a*b;
				cout << "Hasil = " << hasil;
			case 4:
				hasil = a/b;
				cout << "Hasil = " << hasil;
		}
	
	}
	return 0;
}
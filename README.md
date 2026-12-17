#include <iostream>
using namespace std;

int main()
{
    int Menu, LoaiXe, h, DonGia;

    cout << " Menu===============================" << endl;
    cout << " 0. Thoat chuong trinh" << endl;
    cout << " 1. Loai xe" << endl;
    cin >> Menu;

    switch (Menu)
    {
    case 1:
        cout << "Loai xe============================" << endl;
        cout << " 1. Xe may" << endl;
        cout << " 2. O to" << endl;
        cin >> LoaiXe;

        switch (LoaiXe)
        {
        case 1:
            cout << "Nhap so gio gui xe: ";
            cin >> h;
            if (h < 1 || h > 24)
            {
                cout << "So gio gui xe khong hop le." << endl;
            }
            else
            {
                DonGia = 5000 * h;
                if (h >= 8)
                    DonGia = DonGia * 90 / 100;

                cout << "Don gia la: " << DonGia << endl;
            }
            break;

        case 2:
            cout << "Nhap so gio gui xe: ";
            cin >> h;
            if (h < 1 || h > 24)
            {
                cout << "So gio gui xe khong hop le." << endl;
            }
            else
            {
                DonGia = 15000 * h;
                if (h >= 8)
                    DonGia = DonGia * 90 / 100;

                cout << "Don gia la: " << DonGia << endl;
            }
            break;

        default:
            cout << "Lua chon khong hop le." << endl;
            break;
        }
        break;

    case 0:
        cout << "Thoat chuong trinh." << endl;
        break;

    default:
        cout << "Lua chon khong hop le." << endl;
        break;
    }

    return 0;
}


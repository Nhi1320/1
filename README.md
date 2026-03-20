#include <iostream>

using namespace std;
// Hàm tính ước chung lớn nhất
int ucln(int t, int m)
{
    while (m!=0)
    {
        int temp = m;
        m=t%m;
        t=temp;
    }
    return t;
}

int main()
{
// Nhập phân số và kiểm tra mẫu số
    int t,m;
    while (true)
    {
        cin >> t >> m;

        if(m!=0)
    {
        cout<< "UCLN( "<<t<<","<<m<<" ) = " << ucln(t,m)<<endl;
        break;
    }

    else
        {cout<< "Khong dung dinh dang. Vui long nhap lai!";
        cin.clear();
        cin.ignore(1000,'\n');}

    }
// Tính phân số tối giản
    int RutGonTu=t/ucln(t,m);
    int RutGonMau=m/ucln(t,m);
// Phân số sau tối giản
    cout<< "Phan so sau khi rut gon: "<<RutGonTu<< " "<<RutGonMau<<endl;

    return 0;
}

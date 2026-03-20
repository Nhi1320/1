#include <iostream>
using namespace std;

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
        {
        cout<< "Khong dung dinh dang. Vui long nhap lai!";
        cin.clear();
        cin.ignore(1000,'\n');
        }
    }
    int RutGonTu=t/ucln(t,m);
    int RutGonMau=m/ucln(t,m);
    cout<< "Phan so sau khi rut gon: "<<RutGonTu<< " "<<RutGonMau<<endl;
    return 0;
}

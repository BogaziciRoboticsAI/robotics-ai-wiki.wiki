İstenilen fonksiyon şu şekilde olaiblir.(orting fonksiyonu)

double orting(vector<double> h)
{
    double a = 0;
    for(int i =0; i<h.size(); i++){
        a = a + h[i];
        //double *p;//
        //p = &a;//
        }
    cout<< "ortalama = "<< a/(h.size());
    return a/(h.size()) ;   
}
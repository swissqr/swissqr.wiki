In diesem Blog demonstrieren wir den Zugriff auf unser <a href="/docs/" target="_blank" rel="noopener noreferrer">SwissQR REST API </a>mit C++.

Dieser Blog behandelt den Zugriff von C++ via libcurl. libcurl ist normalerweise bei modernen Linuxdistribution bereits installiert. Unter Microsoft Windows kann beispielsweise <a href="https://www.cygwin.com/" target="_blank" rel="noopener noreferrer">cygwin</a> verwendet werden.
Weitere Informationen zu libcurl finden Sie <a href="https://curl.haxx.se/libcurl/" target="_blank" rel="noopener noreferrer">hier</a>

## Erstellen eines Zahlteils

```C++

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

/* 
 * File:   main.cpp
 * Author: Andrej Dimic
 *
 * Created November 2017
 */

#include <cstdlib>
#include <iostream>
#include <curl/curl.h>
#include <cstring>
#include <string>

using namespace std;

string urlEncode(string str) {
  string new_str = "";
  char c;
  int ic;
  const char* chars = str.c_str();
  char bufHex[10];
  int len = strlen(chars);

  for (int i = 0; i < len; i++) {
    c = chars[i];
    ic = c;
    if (isalnum(c) || c == '/' || c == '&' || c == '=' || c == '-' || c == '_' || c == '.' || c == '~')
      new_str += c;
    else
    {
      sprintf(bufHex, "%X", c);
      if (ic < 16)
        new_str += "%0";
      else
        new_str += "%";
      new_str += bufHex;
    }
  }
  return new_str;
}

/*
 * 
 */
int main(int argc, char** argv) {
  CURL *curl;
  CURLcode res;
  struct curl_slist *list = NULL;
  FILE* file = NULL;

  string params[] = {"ReferenceType", "IBAN", "Reference",
    "CreditorName", "CreditorStreet", "CreditorHouseNumber", "CreditorPostalCode", "CreditorCity", "CreditorCountry",
    "UltimateCreditorName", "UltimateCreditorStreet", "UltimateCreditorHouseNumber", "UltimateCreditorPostalCode", "UltimateCreditorCity", "UltimateCreditorCountry",
    "Mesage",
    "DebitorName", "DebitorStreet", "DebitorHouseNumber", "DebitorPostalCode", "DebitorCity", "DebitorCountry",
    "Amount", "pageFormat", "language", "licenseKey"};

  string values[] = {"QRR", "CH4431999123000889012", "210000000003139471430009017",
    "Robert Schneider AG", "Rue du Lac", "1268/2/22", "2501", "Biel", "Schweiz",
    "Robert Schneider Services Switzerland AG", "Rue du Lac", "1268/3/1", "2501", "Biel", "Schweiz",
    "QWERTY",
    "Pia-Maria Rutschmann-Schnyder", "Grosse Marktgasse", "28", "9400", "Rorschach", "Schweiz",
    "8200.75", "A4", "fr", "Lizenzschluessel"};
  
  int paramsSize = sizeof (params) / sizeof (params[0]);
  int i;
  string paramString = "", encodedString="";

  for (i = 0; i < paramsSize; i++)
  {
    paramString = paramString + params[i] + "=" + values[i];
    if (i < (paramsSize - 1))
      paramString = paramString + "&";
  }
  encodedString=urlEncode(paramString);
  encodedString="https://swissqr.ch/service/simpleswissqr/paymentslip?"+encodedString;

  /* In windows, this will init the winsock stuff */
  curl_global_init(CURL_GLOBAL_ALL);

  /* get a curl handle */
  curl = curl_easy_init();
  if (curl) {
    file = fopen("paymentslip.jpg", "w");

    curl_easy_setopt(curl, CURLOPT_URL, encodedString.c_str());
    // disable SSL checking
    curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, false);
    curl_easy_setopt(curl, CURLOPT_HTTP_VERSION, CURL_HTTP_VERSION_1_0);
    curl_easy_setopt(curl, CURLOPT_HTTPGET, 1L);
    list = curl_slist_append(list, "Accept: image/jpeg");
    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, list);
    // write paymentslip to file
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, file);

    /* Perform the request, res will get the return code */
    res = curl_easy_perform(curl);
    /* Check for errors */
    if (res != CURLE_OK)
      fprintf(stderr, "call to swissqr-service failed: %s\n", curl_easy_strerror(res));

    /* always cleanup */
    curl_easy_cleanup(curl);
    fclose(file);
  }
  curl_global_cleanup();
  return 0;
}
```

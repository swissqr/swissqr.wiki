In diesem Blog demonstrieren wir den Zugriff auf unser <a href="/docs/" target="_blank" rel="noopener noreferrer">SwissQR REST API </a>mit Pascal.

Dieser Blog behandelt den Zugriff von Pascal via libcurl. libcurl ist normalerweise bei modernen Linuxdistribution bereits installiert. Unter Microsoft Windows kann beispielsweise <a href="https://www.cygwin.com/" target="_blank" rel="noopener noreferrer">cygwin</a> verwendet werden.
Als Binding zu libcurl verwenden wir in untenstehenden Beispiel <a href="http://curlpas.sourceforge.net/" target="_blank" rel="noopener noreferrer">curlpas</a>. Selbstverständlich können auch andere Bindings eingesetzt werden. Eine Liste finden Sie <a href="https://curl.haxx.se/libcurl/bindings.html" target="_blank" rel="noopener noreferrer">hier</a>.
<h3>Erstellen eines Zahlteils</h3>
<pre>program SwissRest2;

{$R *.RES}

uses
  SysUtils, Classes, Windows, curl_h, curlobj;

const
  ARRAY_SIZE    = 26;
  MAXCHAR_SIZE  = 100;

var
  curl      : TCurl;
  aList     : TCurlRWList;
  p, p2     : PChar;

  i       : Integer;
  Fields  : Array [1..ARRAY_SIZE] of Array [0..MAXCHAR_SIZE] of char;
  Values  : Array [1..ARRAY_SIZE] of Array [0..MAXCHAR_SIZE] of char;

function URLEncode(s, s2: PChar): PChar;
  var
    i, x  : integer;
  begin
    x:=0;
    for i := 0 to StrLen(s)-1 do
    begin
      //not really stylish but it works
      if not (s[i] in ['A'..'Z', 'a'..'z', '0'..'9', '-', '_', '~', '.', ':', '/', '?', '&amp;', '=']) then begin
        s2[x] := '%';
        x:=x+1;
        s2[x] := PChar(inttohex(ord(s[i]), 2))[0];
        x:=x+1;
        s2[x] := PChar(inttohex(ord(s[i]), 2))[1];
        x:=x+1;
      end else begin
        s2[x] := s[i];
        x:=x+1;
      end;
    end;
    Result:=s2;
  end;

begin
  GetMem(p, 2048);
  GetMem(p2, 2048);

  Fields[1]:='ReferenceType';
  Fields[2]:='IBAN';
  Fields[3]:='Reference';

  Fields[4]:='CreditorName';
  Fields[5]:='CreditorStreet';
  Fields[6]:='CreditorHouseNumber';
  Fields[7]:='CreditorPostalCode';
  Fields[8]:='CreditorCity';
  Fields[9]:='CreditorCountry';

  Fields[10]:='UltimateCreditorName';
  Fields[11]:='UltimateCreditorStreet';
  Fields[12]:='UltimateCreditorHouseNumber';
  Fields[13]:='UltimateCreditorPostalCode';
  Fields[14]:='UltimateCreditorCity';
  Fields[15]:='UltimateCreditorCountry';

  Fields[16]:='Message';

  Fields[17]:='DebitorName';
  Fields[18]:='DebitorStreet';
  Fields[19]:='DebitorHouseNumber';
  Fields[20]:='DebitorPostalCode';
  Fields[21]:='DebitorCity';
  Fields[22]:='DebitorCountry';

  Fields[23]:='Amount';
  Fields[24]:='pageFormat';
  Fields[25]:='language';
  Fields[26]:='licenseKey';

  Values[1]:='QRR';
  Values[2]:='CH4431999123000889012';
  Values[3]:='210000000003139471430009017';

  Values[4]:='Robert Schneider AG';
  Values[5]:='Rue du Lac';
  Values[6]:='1268/2/22';
  Values[7]:='2501';
  Values[8]:='Biel';
  Values[9]:='Schweiz';

  Values[10]:='Robert Schneider Services Switzerland AG';
  Values[11]:='Rue du Lac';
  Values[12]:='1268/3/1';
  Values[13]:='2501';
  Values[14]:='Biel';
  Values[15]:='Schweiz';

  Values[16]:='QWERTY';

  Values[17]:='Pia-Maria Rutschmann-Schnyder';
  Values[18]:='Grosse Marktgasse';
  Values[19]:='28';
  Values[20]:='9400';
  Values[21]:='Rorschach';
  Values[22]:='Schweiz';

  Values[23]:='8455.75';
  Values[24]:='A6';
  Values[25]:='de';
  Values[26]:='Lizenzschluessel';

  StrCopy(p, 'https://swissqr.ch/service/simpleswissqr/paymentslip?');
  for i:=1 to ARRAY_SIZE do
  begin
    StrCat(p, Fields[i]);
    StrCat(p, '=');
    StrCat(p, Values[i]);
    if i&lt;ARRAY_SIZE then
      StrCat(p, '&amp;');
  end;
  URLEncode(p, p2);

  //we want the paymentslip as pdf
  aList:=TCurlRWList.Create;
  aList.Add('Accept: application/pdf');

  curl:=TCurl.Create(nil);
  curl.URL:=p2;
  curl.HttpHeader:=aList;
  curl.OutputFile:='C:\Projekte\Delphi\curl2\paymentslip.pdf';
  curl.Perform;

  //this frees also Object aList that was assigend to curl.HttpHeader
  curl.Free;

  FreeMem(p, 2048);
  FreeMem(p2, 2048);
end.
</pre>
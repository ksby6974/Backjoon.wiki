# **Stream**

https://learn.microsoft.com/ko-kr/dotnet/api/system.io.streamreader?view=net-8.0

문자를 읽는 TextReader
Console.Write("")는 출력속도가 거의 최하위급.
때문에 성능향상을 위해(무려 10배 차이) Stream을 이용하는 것이 좋다

## using
using System.IO

## 선언

StreamReader name = new StreamReader(string s);

### 예시
StreamReader sr = new StreamReader(Console.OpenStandardInput());

_※ OpenStandardInput()은 표준 입력 스트림을 반환_

StreamWriter sw = new StreamWriter(Console.OpenStandardOutput());

_※ OpenStandardOutput()은 표준 출력 스트림을 반환_

## 리소스 해제

sr.Close();
sw.Close();
### 32Bit Release Unicode 기준

Case1. 
StdAfx.cpp(12): fatal error C1083: Cannot open include file: 'atlimpl.cpp': No such file or directory
VS 2015) at least atlimpl.cpp is not even present. 
그냥 삭제

Case2.
MFDCM45V9.lib를 못찾는 문제
../Runtime/MFDCM45V9U.lib

Case3.
LIbGen... 감당 안됨... 빌드 자체가 안됨... 이건 패스 해야 할듯??
D:\Work\Source\Lib\INFINITT_LIB\INFINITT_LIB36V9
D:\Etc\Share_Lib\LibGen-RC-45-V9_Migration\Library\MC3ADV-4.5.0-008-91204-w32\mc3inc
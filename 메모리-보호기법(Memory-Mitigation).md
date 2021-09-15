# NX Bit / DEP
: 꺼져있으면 쉘코드 사용 가능
NX는 Non-Excutable의 약자로 코드가 저장되는 영역을 제외한 모든 영역에서의 실행권한을 제한하는 기법이다. DEP는 Data Excution Prevention으로 결국 둘이 같은 의미이다.
# Stack Canary
: 켜져있으면 BOF 할때 카나리 보존해야함.
버퍼와 SFP사이에 추가되는 메모리 영역
변조되는 값을 감지해서 프로그래밍 자체적으로 종료시킨다.
# PIE
: 함수 주소 유출해서 오프셋 빼서 베이스 구하기(libc base 아님!!!)
Position Independent Executable의 약자로 바이너리 주소를 상대적인 주소로 랜덤하게 매핑시키는 기법
PIE는 모든영역을 보호한다.
ASLR은 데이터영역의 주소는 고정되지만 PIE는 모든영역을 랜더마이징하기 때문에 데이터영역의 주소도 바뀐다.
오프셋은 바뀌지 않는다. 그러므로 base주소를 대상으로 오프셋을 이용하여 상대적인 주소를 잡아줘야한다.
# RELRO
: Partial : GOP Write 가능
: Full : GOP Write 불가능
Relocation Read-Only의 약자로 메모리가 변경되는걸 방지하는 기법이다. partial과 Full로 나뉨
Partial의 경우  got가 wirtable이고, 함수를 호출하면 해당 함수의 주소를 받아온다.
Full은 got가 read-only상태로 ELF를 실행하면 got에 모든 lib주소가 바인딩된다.
.ctors,
.dtors,
.jcr,
.dynamic,
.got 섹션에 데이터를 쓸 수 없어진다.
# ASLR
스택이나 힙 등의 주소를 랜더마이징해서 실행시 마다 주소가 바뀌게 하는 기법이다. 

Nop sled기법(0x90)으로 주소가 맞을 때 까지 굴려도 되는데 이건 요세 잘 안먹힌다고 한다.
심볼릭링크로 고정된 주소에서 함수가 실행되게 하면 된다.
그 외에 imagebase나 setarch 등의 요소가 있다.
-- 공식 xilinx 안내 => [xilnix](https://www.xilinx.com/products/design-tools/ise-design-suite.html)  
-- 사용 fpga = xc3s2000  
  
# xilinx ISE 개발툴에 대하여  
## ISE와 Vivado
xilinx는 ISE에 대한 지원을 2013.10.13까지 하고 종료.
이후부터는 Vivado로 올인.  
따라서, 모델에 따라 어느 개발툴을 사용할 수 있는지 고려 필요.  

## ISE 지원 모델 및 지원 운영체제
### 지원모델
 Spartan®-6, Virtex®-6, CoolRunner™ devices 포함 이전 모델들
### 지원운영체제
리눅스, 윈도우 xp/7/server,  
*윈도우 10 (아래 설치 항목에 있는 별도 설정 과정을 거쳐야 사용가능)


# xilinx 설치
## xilinx 14.7
[xilinx 14.7 download](https://www.xilinx.com/registration/sign-in.html?oamProtectedResource=wh%3Dwww.xilinx.com%20wu%3D%2Fmember%2Fforms%2Fdownload%2Fxef.html%3Ffilename%3DXilinx_ISE_DS_Win_14.7_1015_1.tar%20wo%3D1%20rh%3Dhttps%3A%2F%2Fwww.xilinx.com%20ru%3D%252Fmember%252Fforms%252Fdownload%252Fxef.html%20rq%3Dfilename%253DXilinx_ISE_DS_Win_14.7_1015_1.tar)  
*다운로드전 xilinx 가입 필요*  
  
1. Install 과정 중 select products to install에서 ISE Design Suite Logic Edition 선택
1. Install 과정 중 select destination directory에서 원하는 설치 경로에 설정
1. 다른 과정은 전부 그대로 두거나 동의 후 넘김 + winPcap설치

## 윈도우10에서 설정
Fixing Project Navigator, iMPACT and License Manager

Note: I am assuming you are using ISE 14.7 and have installed it to the default location

1. Open the following directory: C:\Xilinx\14.7\ISE_DS\ISE\lib\nt64
1. Find and rename libPortability.dll to libPortability.dll.orig
1. Make a copy of libPortabilityNOSH.dll (copy and paste it to the same directory) and rename it libPortability.dll
1. Copy libPortabilityNOSH.dll again, but this time navigate to C:\Xilinx\14.7\ISE_DS\common\lib\nt64 and paste it there
1. In C:\Xilinx\14.7\ISE_DS\common\lib\nt64 Find and rename libPortability.dll to libPortability.dll.orig
1. Rename libPortabilityNOSH.dll to libPortability.dll

Fixing PlanAhead not opening from 64-bit Project Navigator

PlanAhead will not open when you are running 64-bit Project Navigator (e.g. for I/O Pin Planning), it just displays the splash screen but never opens.

To fix it, we have to force PlanAhead to always run in 32-bit mode.

1. Open C:\Xilinx\14.7\ISE_DS\PlanAhead\bin and rename rdiArgs.bat to rdiArgs.bat.orig
1. Download [win8planaheadfix.zip](https://github.com/Hgeun/digital-logic/files/2205871/win8planaheadfix.zip)
1. Extract it. You should now have a file named rdiArgs.bat
1. Copy the new rdiArgs.bat file to C:\Xilinx\14.7\ISE_DS\PlanAhead\bin  
  
출처 : [Guide: Getting Xilinx ISE to work with Windows 8 / Windows 10 (64-bit)](http://www.eevblog.com/forum/microcontrollers/guide-getting-xilinx-ise-to-work-with-windows-8-64-bit/)  
  
# ISE 라이센스  
  
- ISE에서 지원하는 모든 모델을 한시적으로 이용하고 싶다면 30일 라이센스 사용  
- ISE webpack edition에서 지원하는 모델만 이용한다면 webpack 라이센스 사용  
  
## ISE 30일 라이센스로 등록하기
1. ISE Project Navigator에서 메뉴바에서 Help -> Manage License... 클릭  
1. Xilinx License Configuration Manager 창이 켜지고, Acquire a License 탭에서 Start 30 Day Evaluation 선택 후 Next 클릭
1. Connect Now 클릭 후 로그인
1. Product Licensing - Name and Address Verification 항목 채우고 Next
1. Vivado Design Suite (No ISE): 30-Day Evaluation License 선택하고 Generate Node-Locked License 클릭
1. 메일로 라이센스 파일을 저장 
1. Xilinx License Configuration Manager에서 Manage Licenses 탭으로 이동
1. Load License... 클릭하여 저장한 라이센스 파일을 로드

## ISE webpack 라이센스 지원 모델
단, all이라 표시된 모델도 ISE 지원이 종료된 시점 이후로   
출시된 모델은 다시 찾아볼 필요 있음.  
또한, xilinx의 라이센스 정책에 따라 변경될 수 있으므로  
공식 홈페이지에서 정확한 확인이 필요함.
![webpack](https://user-images.githubusercontent.com/33209778/42881648-c347a738-8ad2-11e8-8c14-2d41298618f5.png)
 
## Vivado webpack 라이센스 지원 모델
![webpack](https://user-images.githubusercontent.com/33209778/42916365-d0a023fc-8b3f-11e8-9150-b276698df12c.png)

먼저 opencv설치법은 우분투 기준으로는 
    
    sudo apt-get install opencv-python
을 사용하거나 
    
    sudo pip install opencv-python
를 사용해서 설치합니다.


이제 tensorflow object detective api를 사용하기위해선 4가지 패키지를 설치해야합니다.
    
    sudo pip install jupyter
를 설치하려는데 

만약 패키지를 다운받다가 Exception이라는 에러가 뜬다면 우선 OS update가 안되어있거나 pip의 upgrade가 안되어있다는겁니다.
그래서

    sudo pip install --upgrade pip // pip 업데이트

    sudo apt-get update // 해당 os 업데이트
를 받아줍니다. 

그래서 나머지 3개의 다운받아야할 패키지는 

    sudo pip install pillow

    sudo pip install lxml

    sudo pip install matplotlib

    sudo apt-get install proto-compiler // 리눅스 전용
을 설치받아야합니다. 다 같은 에러가 뜬다면 대부분이 업데이트의 문제입니다.

그래서 이제

     git clone https://github.com/tensorflow/models.git // 다운로드를 받고

setup.py를 열어서 다운로드를 마칩니다. 

그다음은 직접 models/object-detective/models에 들어갑니다
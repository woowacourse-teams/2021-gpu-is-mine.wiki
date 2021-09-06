## 1. 성능 예산 세우기
저희 서비스의 경우 다른 팀들과 달리 다소 폐쇄적인 성격을 가진 서비스입니다. 

또한 이미지와 같은 정적 리소스의 양이 / 거의 없기 때문에 / 이미지와 같은 파일 보다는 / 

실제 프로그램 실행에 필요한 / js 번들 사이즈를 지표로 삼았습니다. 

추가로 light house 툴을 활용하여 / 전반적인 성능 측정을 진행하였습니다.

이미지와 같은 정적 리소스가 거의 없다. 정적 리소스는 JS파일 뿐이다. -> JS 번들 사이즈를 줄인다


## 1. 성능 분석

### webpagetest.org

<details>
<summary>  `/member/login`  </summary>

![www webpagetest org_result_210906_BiDcQ2_afdfa4ea4f7ef56e5f084038aeba3477_1_details_](https://user-images.githubusercontent.com/31029000/132163553-aa080b1b-a85f-4e57-881f-a9e51f0d153e.png)

</details>




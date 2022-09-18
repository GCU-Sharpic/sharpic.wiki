# Meeting Report - 22.08.31, WED

> **Summary of work**

> 전체적인 부분에서

> Web → App 이식 (Webview 써서 WebApp 형태로 확장할 수 있도록: processing 다 됨. 근데 size 조절 필요) → 이거 할 수 있도록 노력

- > **Frontend: Basic functionallity** **::Things done::**: Basic startpage, user page, log-in/register and image upload **::Things to do::**: In conjunction with the Web Server, showing a personal screen **::for each user::**. → Demo 와 최대한 똑같이
- > **Web server** **::Things done::**: [Implement login and registration features](https://github.com/GCU-Graduate-Project-Sharpic/Backend/pull/3), [Add image API and Dockerfile for testing](https://github.com/GCU-Graduate-Project-Sharpic/Backend/pull/9), 
                           Added url redirection when session auth fail, Generated connection with frontend. → **::Work properly::**
- > **Storage (SQL) - ::Things to do::** We are considering **two** methods. **1. Use postgresql database for storage and manage images** (= Create our own storage)
2. Google drive API for storage (= Use commercial drive as temporal)
- > **Super resolution** Image & video super resolution **::Things done::**: Generated Full-flow test sequence. (Run as shell), Connection with Storage Server (using Drive) **::Things to do::**: Connect with storage (**using postgresql**)
→ 인상적이지 않아도 재밌는거→ opencv 간단하게 processing (색감 조정 등등 다양한 라이브러리 참조)

---

### Developing Environment

+ **Github organiser (~ 07/23)**

   Frontend / Web server / Storage server / SR server

   Meeting at every Friday 14:00

+ **Build Environment → Docker**

   By using Docker, we made it easier to synchronising with each other and to test others' development easily.

   (Except SR part - Because of Cuda Version, I couldn't match the PyTorch version. )

### Implemented Frontend features - React

- > Basic screen

![Frontend.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/3D9CCCEE-241C-4597-BD4B-404903E35024_2/I9DSF0E21bEJqZGybb1VEZNoZCxPLTtIGzlYNXQeYAoz/Frontend.png)

- > Picture upload

![Frontend2.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/50D352F9-4993-4909-9B6F-40A1909231D2_2/5xkwsP45fswxCismLgEk5qrPkLFtyhsJFomkW8dTKHsz/Frontend2.png)

---

### Implemented Web & Storage server features - Go lang

- > **Handler of each usage** - handler.go
- image.go
- user.go

![스크린샷 2022-08-31 13.29.47.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/4856EDCF-1C7F-480A-A494-297E507F044E_2/j2Kdy0avMbRvgpb8hLOBhWlnJxeerpqU03nukZptpjIz/%202022-08-31%2013.29.47.png)

![스크린샷 2022-08-31 16.15.51.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/ED6E1C9C-7CA6-4C57-8815-4F1ADD135AC7_2/OSHebTCNViMpYmTCVJ3x2ozGx1mqjB6LcgOqIZZWbNsz/%202022-08-31%2016.15.51.png)

### Postgresql - Image API usage

![스크린샷 2022-08-31 16.18.12.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/A14D85CC-96BE-4C5F-9761-15B3CEC966C4_2/o8ZVfA2px5aUMQqVtU2BIgzMna4RT2EXhA1UnhKW1CIz/%202022-08-31%2016.18.12.png)

![KakaoTalk_Photo_2022-08-31-16-11-39 005.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/69CB17DD-CFE0-4AD9-BB71-015FFA37B1E7_2/hv0n6uSBccPu5gXnP2le0tkqUEEIXtaLb0eWbydxoN0z/KakaoTalk_Photo_2022-08-31-16-11-39%20005.png)

- > Download image from commercial drive server - May be refactoring in the above manner.

![스크린샷 2022-08-31 13.39.07.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/D0852341-7CF8-4C0E-B079-DE06BB0E235F_2/1e0FiZR2mI3YpmAmfg8lfkIqzsXg5N2tqMLxyn0tAR4z/%202022-08-31%2013.39.07.png)

---

### Implemented SR features - Python

- > **Image SR** Generated running executable file

![스크린샷 2022-08-31 15.10.38.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/0A9D0F63-7A28-4E3B-9F97-708BCC483AB5_2/x6ezrnTmnd58lwB6SiFLrhu9U3KnVoA18NEyKkey6Xwz/%202022-08-31%2015.10.38.png)

---

### Things to do

+ **Generate Full-Flow test sequence. (Within September)**

   From Frontend to Server, the goal is to produce a ::full-flow with one test::.

   After the above work is completed, it will be carried out by ::increasing the completeness:: of each part.

---


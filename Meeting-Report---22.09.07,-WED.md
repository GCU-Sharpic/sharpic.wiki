# Meeting Report - 22.09.07, WED

> **::Summary of work::**

- > **Frontend - IMPROVEMENT** Merged Log-in/Register with Main page. 
→ Refactored http link structure. (sharpic/login and sharpic/signup)
- > **Web server** The functions of it (User log-in, Register) are implemented.
However, the test is not yet combined with Frontend.
- > **Storage server - IMPROVEMENT** Complete the format for PostgreSQL image storage.
[ id, image_name, image_file, owner(= username), sr ]
It is easy to test by building a 24-hour server(= Raspberry Pi).
- > **Super resolution - IMPROVEMENT** Image & Video super resolution
→ Apply postgresql and send-receive image with Storage server. (Storage server is run on Raspberry Pi)
→ Import the photo from the server, perform the SR, and then return it to the server. (But yet, No automation)

# Frontend - Merge main page with log-in page

→ main: ~.com/
→ log-in: ~.com/login
→ register: ~.com/signup

![Frontend.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/3D9CCCEE-241C-4597-BD4B-404903E35024_2/I9DSF0E21bEJqZGybb1VEZNoZCxPLTtIGzlYNXQeYAoz/Frontend.png)

![Frontend2.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/8636D3EC-BB9E-49AE-9E2F-0492D3C6C5B8/50D352F9-4993-4909-9B6F-40A1909231D2_2/5xkwsP45fswxCismLgEk5qrPkLFtyhsJFomkW8dTKHsz/Frontend2.png)

# Server-super_res

→ Store & Fetch images to/from server.

![스크린샷 2022-09-06 20.44.46.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/B8E48C1F-9B0E-4CC4-BB09-B2E7275C70AB/77ECF645-6720-4E4E-95DD-166F9EE49352_2/O9Pq10w3lgM0VliezvFOLdf6e0wyOSCQpEEMYOLtkQsz/%202022-09-06%2020.44.46.png)

![스크린샷 2022-09-06 20.45.17.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/B8E48C1F-9B0E-4CC4-BB09-B2E7275C70AB/ADCE2BD7-914F-421E-BF5E-1985A2881F9B_2/eSYNofSUpU29AHpffytZCueixHMKbEGUaUCIIAeJjgcz/%202022-09-06%2020.45.17.png)

![스크린샷 2022-09-06 20.45.54.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/B8E48C1F-9B0E-4CC4-BB09-B2E7275C70AB/0BB09A1C-3BCF-44F8-8854-22E66039E192_2/gw9GqelYWZtxfhlFH7kGy9MoZFBGJouMVPJmQ8JlyQMz/%202022-09-06%2020.45.54.png)

---

### Future plan

+ **Generate Full-Flow test sequence.(Within September)**

   From Frontend to Server, the goal is to produce a ::full-flow with one test::.

   After the above work is completed, it will be carried out by ::increasing the completeness:: of each part.

+ **For frontend**

   Implement function that act as sending images into server. (using AXIOS)

+ **For frontend-server**

   Login implements the ability to show the screen that suits each user.

+ **For server-super_res**

   Generate automatic flow, using Daemon. (Not while True)

---


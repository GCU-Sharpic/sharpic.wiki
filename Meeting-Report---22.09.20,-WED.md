**::Summary of work::**

- **Frontend & Web server** Error occurs when trying to concatenate web server and react.
The expectation of why the problem arises is related to the `version problem`.
- **Storage-Image processing server** → Work finished, needs additional function

# Needs of refactor
The structure of the current code is a bit complicated, but it needs to be improved.

First of all, in the case of the ImageUploader module, we need to change it to use the npm module instead of including the module's source code. This further simplifies the source code and allows us to use the latest modules currently in active development.

Second, all the components and ImageUploader source files are shuffled in the component directory, and we need to refactor it.

# Frontend - Web Server

**Frontend**

Added experimental version of image upload function using axios and form-data.

Currently, only one image can be uploaded.

In addition, automatic redirect has been added at login and signup.
---

+ The current Backend implementation has multiple duplicate commands that return the same page for the URL routing of the react app.
In addition, due to the limitation of the redirect implementation of session auth, duplicate calls of session auth can also be checked.

https://stackoverflow.com/questions/27928372/react-router-urls-dont-work-when-refreshing-or-writing-manually  
It is necessary to clean up the URL routing method by referring to the link above and reimplement the code.

# Backend Server

Fixed an issue where user authentication was not handled properly.

However, it is not structurally clean, so it needs to be refactored later.

# Image processing server

Left side: PostgreSQL image storage server, Right side: SR Processing server.
PostgreSQL server: Localhost(Because of the problems related to Frontend. It may works on Rasberry Pi when problems are resolved. )
SR Processing server: Macbook GPU server(MPS Acceleration).   **::Phase 1::** → Load images from storage server into SR processing server, where user(= owner is ‘Cho’).

![스크린샷 2022-09-13 21.45.24.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/EDC0A069-9A9D-470D-8AE4-45C09DC109A2_2/UlYi0smRpxFMKUvsXLmFSippIEpce2VLEywi2zCHpfEz/%202022-09-13%2021.45.24.png)

![스크린샷 2022-09-13 21.45.51.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/EAFEADA5-2C28-45FA-A35F-4CAB4F89080C_2/1opfTSyBFE1INAcIsWIfxCT6P2Pu1ddwTn1FP2zDHh4z/%202022-09-13%2021.45.51.png)

**::Phase 2::** → Load model and upscale lr images.

![스크린샷 2022-09-13 21.53.12.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/FCE19B80-DE6D-4082-AC0D-86E0733E10F9_2/678ESX1s6Hys5n8OmHJhwevwKbuhhtuZ1iaP9hwMMa8z/%202022-09-13%2021.53.12.png)

![스크린샷 2022-09-13 21.53.53.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/0F683A82-7484-4991-A371-31E96674A50D_2/cMc6ULweBEZ4yRy6jVJdyl9gm0Q3KKStSJK0FdGJdaUz/%202022-09-13%2021.53.53.png)

**::Phase 3::** → Upload recon hr images into PostgreSQL server.

![스크린샷 2022-09-18 22.48.12.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/98942B1C-5EBE-425E-9006-D7D95B8513BD/313EEC74-D3F6-4418-8D84-EDEF65A9DA14_2/7G49uuApWWCOz2vTuIwhVQuFyxIMQ3RjXggr1kfkEBEz/%202022-09-18%2022.48.12.png)

![스크린샷 2022-09-18 22.48.23.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/98942B1C-5EBE-425E-9006-D7D95B8513BD/C26A4973-D9EA-4270-AADC-7EC8FFD41E32_2/7nlzya2VfvkGXLyZ7dqWDhbOwTINEnh8iQ4a81JG0J4z/%202022-09-18%2022.48.23.png)

![스크린샷 2022-09-18 22.54.24.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/98942B1C-5EBE-425E-9006-D7D95B8513BD/A01F5F66-0069-48D6-A305-62AE857EEBA2_2/FOyuj1B3MczNmI456I4nw4QWn0oEjoHjnr2DluOF348z/%202022-09-18%2022.54.24.png)

![스크린샷 2022-09-18 22.54.16.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/98942B1C-5EBE-425E-9006-D7D95B8513BD/4B4943C2-34FC-47FD-96F2-F6E9D4B8E9CA_2/s69vSZxwyzBQuV48cxIT2xL1EqhrUtsmomt8exnsE6wz/%202022-09-18%2022.54.16.png)

**Cycle above process**

### Future plan

+ **Generate Full-Flow test sequence.(Within September)**

   From Frontend to Server, the goal is to produce a ::full-flow with one test::.

   After the above work is completed, it will be carried out by ::increasing the completeness:: of each part.

+ **For frontend & Web server**

   Try to fix bugs related to execution, and complete link

+ **For image processing**

   Add additional features using openCV. (color conversion, gray scale …)

---


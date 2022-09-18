# Meeting Report - 22.09.14

> **::Summary of work::**

- > **Frontend & Web server - ::BUG::** Error occurs when trying to concatenate web server and react.
The expectation of why the problem arises is related to the `version problem`.
- > **Storage-Image processing server** For Image super-resolution server
→ **Automation process(From download image ~ Super-resolution)**. It can now automatically
    1. **Check** there are some images which *need to be processed*.
       (If image is already upscaled, it also check that state and don't execute upscale method) → **::Done::**     2. Then, **save it into poastgreSQL** rasberry pi server. → **::Bug::** → Upper process currently loop using while True.

# Frontend - Web Server: Problem Description

![스크린샷 2022-09-14 11.29.12.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/AB759DBE-8185-4149-B626-801075C74C96_2/xYDHgAsx0t6EDEtCnuOeir2TNbhtva6wvs6qhtWjOS0z/%202022-09-14%2011.29.12.png)

![스크린샷 2022-09-14 11.29.21.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/16646265-980D-4ED6-B46D-4768D4DC7B2B_2/aqPsdqPhj9dvO4FQf35xAZdHwGyytU1hGvCTuos6wdsz/%202022-09-14%2011.29.21.png)

When start the temporary web server with the `npm run start` command to test the web page, it **works without any problems**.

![스크린샷 2022-09-14 11.35.08.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/B9C4CDC3-A4E3-47FD-8784-39F6CC12A53A_2/erb9TKNPxgcoYWqYYrovMSE3yzsbLu6aNxHGMxkZe2cz/%202022-09-14%2011.35.08.png)

However, there is a problem that a compilation failed error occurs when executing the `npm run build` command to publish on the web server.

# Frontend - Web Server: Research for solve

As a result of the search, I found a information that the above error could be a version problem. [https://stackoverflow.com/questions/45671597/failed-to-minify-the-code-from-this-file](https://stackoverflow.com/questions/45671597/failed-to-minify-the-code-from-this-file)

So, I checked the versions of the libraries currently in use with the `npm outdated` command.

![스크린샷 2022-09-14 11.39.17.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/28B07253-E115-456C-8C89-E6F5BE9A993E_2/9rvHsETRSdrv6JRGiAsgF9x5rnelplQ9gaS1Ap1Y9PMz/%202022-09-14%2011.39.17.png)

Through this, we were able to confirm that many modules were outdated, and especially the `react-scripts, css-loader, and style-loader` modules were very outdated.

Among them, we tried to update the react-scripts module using the command below, and we could run `npm run build` command without error.

```python
npm install --save --save-exact react-scripts@5.0.1
```

![스크린샷 2022-09-14 11.40.22.png](https://res.craft.do/user/full/b31060e6-25f1-77e1-f4be-515283d000dc/doc/7CE17010-B039-4F7B-B6E1-3E3601BD5C46/9646BD36-450A-4442-BC62-1345AC9BFDBB_2/LYEbTcgnm9dipX8fWCw9Cfxx4nQwFastyJypx2WNIswz/%202022-09-14%2011.40.22.png)

But, there was a problem again that the page created in this way did not work properly.
So, we think it will be necessary to update all the modules. This seems a big task to change the code.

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
→ ::**BUG**::

---

### Future plan

+ **Generate Full-Flow test sequence.(Within September)**

   From Frontend to Server, the goal is to produce a ::full-flow with one test::.

   After the above work is completed, it will be carried out by ::increasing the completeness:: of each part.

+ **For frontend & Web server**

   Try to fix bugs related to execution, and complete link

+ **For image processing**

   Fix bug when uploading an image into server.

   Add additional features using openCV. (color conversion, gray scale …)

---


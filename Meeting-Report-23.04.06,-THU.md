## Overview

| Task | Assignee | Timeline |
|------|----------|----------|
| 1. Processing Server Optimization | 조현민 | Ongoing |
| 2. Web Page Improvement | 가은성 | April - May |
| 3. Backend Improvement | 김범기, 이승철 | April - May |


## 0. New Project Name

Updated Deep Learning based Image Restoration Cloud Services

## 1. Processing Server Optimization (조현민)

<img width="50%" alt="스크린샷 2023-04-05 18 05 08" src="https://user-images.githubusercontent.com/20539422/230279389-5ead90b6-5a75-4948-81ee-abe73982bca3.png">

조현민 will improve the processing server by changing its structure, as shown in the above diagram. The current server is slow due to the following issues:

### Current Issues

| Issue | Description |
|-------|-------------|
| I. | Infinite loop (while 1) for processing. |
| II. | Model is loaded for every processing. |

To address these issues, 조현민 will make the following changes:

### Proposed Changes

| Change | Description |
|--------|-------------|
| I. | The DB will send a signal to the processing loop, and the DB will start processing, instead of using an infinite loop SELECT query. |
| II. | The model will be loaded when the DB starts, which will remove the delay caused by loading the model for each processing. |


## 2. Backend Improvement (김범기, 이승철)

### 1. Optimizing processing logic and applying parallelism

<img width="70%" alt="스크린샷 2023-04-06" src="https://user-images.githubusercontent.com/20539422/230279685-1b581081-5de9-4898-9ce7-3b14a671d1fe.png">

The current server structure is that the processing server sends a select query to the database every 3 seconds to check if there is a new image.
Then, if the SR method is assigned to a new image, the image is downloaded and processed.

However, this method requires sending a select query periodically to check whether an image has been received, and concurrency problems may occur when a distributed system is configured.

<img width="70%" alt="스크린샷 2023-04-06" src="https://user-images.githubusercontent.com/71583831/230034952-4de5812e-fea9-4a67-b0a1-bc27ab65c109.png">

Therefore, we want to improve this structure by introducing Apache Kafka and CDC (Chage Data Capture) technology so that processing continues automatically when an image is added without querying the database.

This will be applied along with the structural improvement of the processing server.

This will have the effect of reducing the load on the database and making it easier to configure a distributed system.

### 2. Login authentication security enhancement

<img width="70%" alt="스크린샷 2023-04-06" src="https://user-images.githubusercontent.com/20539422/230281614-17dc5626-e797-4f3e-a347-da3483400cde.png">

Current login systems simply determine who the user is based on the username stored in a cookie when logging in.

This is because we deliberately put off login security. Therefore, we want to improve security by improving it to jwt token-based authentication.

### Proposed Changes

| Change | Description |
|--------|-------------|
| I. | Application of CDC technology using Apache Kafka. |
| II. | Improved login authentication method |

## 3. Web Page Improvement (가은성)

가은성 will work on improving the web page by adding the "Album" and "Share" functions. The implementation timeline is as follows:

### Planned Features

| Feature | Timeline |
|---------|----------|
| Share | April |
| Album | May |

The "Share" function will be implemented in April, followed by the "Album" function in May.



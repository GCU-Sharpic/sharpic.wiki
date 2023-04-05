## Overview

| Task | Assignee | Timeline |
|------|----------|----------|
| 1. Processing Server Optimization | 조현민 | Ongoing |
| 2. Web Page Improvement | 가은성 | April - May |

<img width="1512" alt="스크린샷 2023-04-05 18 05 08" src="https://user-images.githubusercontent.com/71583831/230034952-4de5812e-fea9-4a67-b0a1-bc27ab65c109.png">

## 1. Processing Server Optimization (조현민)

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
| I. | The DB will send a signal to the processing loop, and the DB will start processing, instead of using an infinite loop. |
| II. | The model will be loaded when the DB starts, which will remove the delay caused by loading the model for each processing. |

## 2. Web Page Improvement (가은성)

가은성 will work on improving the web page by adding the "Album" and "Share" functions. The implementation timeline is as follows:

### Planned Features

| Feature | Timeline |
|---------|----------|
| Share | April |
| Album | May |

The "Share" function will be implemented in April, followed by the "Album" function in May.

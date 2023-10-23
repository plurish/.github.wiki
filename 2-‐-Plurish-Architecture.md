## Diagrams
All the images in from sections other than this one are part of the .zip files below

| Plurish Version | File | Description | Date |
| --------------- | ---- | ----------- | ---- |
| 0.1 | [plurish-v0_1-architecture.zip](https://github.com/plurish/.github/files/13078370/plurish-v0_1-architecture.zip) |  | 22/10/2023 |

## v0.1
### Solution Architecture
<img src='https://github.com/plurish/.github/assets/81171856/d6efe5d0-aeb8-4a77-9c0e-94a482e74702' width='900px'>

<u>**Nginx**</u>
- Reverse proxy: it's the one that will redirect
the requests from outside the network to the
right service
- Load balancer: if needed, it will guarantee
all services instances do the same amount
of work

<u>**UI**</u>
- The web app which all users will interact with
- Stack:
    - PHP & Symfony
    - Typescript & Vue.js
    - Sass
    - Webpack

<u>**API Gateway**</u>
- Responsible for getting, formatting and providing the UI requested data
- Stack:
    - PHP
    - Symfony

<u>**External Games API**</u>

3rd party API that will be temporarily used
to get games data, while we don't have
our own Gaming Database

<u>**User DB**</u>

A MySQL database focused on storing 
data related to user authentication and
authorization.

It will probably be replaced by a NoSQL
database in the next versions, given the
eventual necessity to:
- Store unstructured data of
different kind of users, such as developers,
admins and streamers
- Execute much more reads than inserts
and updates, which is generally more
perfomant in NoSQL ones

<u>**Log DB**</u>: A MySQL database to store logs

### Software Architecture
#### User DB

<img src='https://github.com/plurish/.github/assets/81171856/46195bcd-8d24-4457-b9b6-4cb3b9b08f0c' width='900px'>

#### Log DB

<img src='https://github.com/plurish/.github/assets/81171856/5e588af2-1a06-46b8-87f2-90948523cc64' height='350px'>

#### API Gateway
Coming soon...
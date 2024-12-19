## Step 0. Ensure that you have Docker installed

```bash
docker version
```

## Step 1. Download docker-compose.yml

Get [docker-compose.yml](https://wwwin-github.cisco.com/vkumov/sprt/blob/1.x-maintenance/dockerized/docker-compose.yml) and save it somewhere

## Step 2. Change docker-compose.yml

Open `docker-compose.yml` in any text editor and update the following lines:

| Line | Meaning |
| ------ | ------ |
| SPRT_HOSTNAME=my.sprt | Enter your hostname (display only purpose) |
| SPRT_USER_MODE=single | `single` - for single user deployment, `external` - for multi-user with auth through [sprt.cisco.com](https://sprt.cisco.com) | 
| SPRT_USER_UID=user<br>SPRT_USER_GIVEN=User | **For single-user only.** UID and Display name of the user |
| SPRT_USER_SUPER_PASSWORD=<ADMIN_PASSWORD> | **For single-user only.** Password for admin access |
| SPRT_REAL_IP=<REAL_IP_ADDRESS_OF_MACHINE> | Real IP address of the machine where SPRT runs |
| device: <FOLDER_TO_CERTIFICATES> | Local directory where Identity Certificates should be stored |
| device: <FOLDER_TO_LOGS> | Local directory where logs should be stored |

Or you can re-configure `certificates` and `logs` volumes as you wish.

## Step 3. Access images

- Request access to [sprt-readonly](https://myid-groups.cisco.com/group-details/249694) group
- Generate token on [artifactory.devhub-cloud.cisco.com](https://artifactory.devhub-cloud.cisco.com/) and use it to get the images

## Step 4. Start Docker

Execute the following command in the folder where `docker-compose.yml` file is:
```bash
$ docker-compose up -d
```

After some time you should see
```
Starting db.postgres.sprt       ... done
Starting scep.sprt              ... done
Starting redis.sprt             ... done
Starting pxgrider.postgres.sprt ... done
Starting pxgrider.sprt          ... done
Starting sprt                   ... done
```

Once it is up, you should be able to open http://localhost/ to access SPRT
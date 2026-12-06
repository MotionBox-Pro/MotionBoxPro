# MotionBoxPro

**Motion capture from the phones you already own.** Film a performance with two to four phones or cameras, upload the videos, and MotionBoxPro turns them into a 3D skeleton you can check, play on a character and export as a BVH animation file. No markers, no suit and no calibration board.

Live at [motionboxpro.com](https://motionboxpro.com).

## Why
Studio motion capture needs specialised cameras and a studio; even capture suits cost thousands of dollars. In our user study, beginners found uploading and rendering easy. What they struggled with was filming: where to put the cameras, whether they were in sync, and whether the take worked. MotionBoxPro is built around those questions.

## How it works
1. **Detect.** Every frame of every video goes through a pose model (Google MediaPipe or RTMPose) to find the performer's joints.
2. **Sync.** The videos are lined up on a hand clap, or on a chirp sound the site plays, found in the first 10 seconds of each video's sound.
3. **Calibrate.** The performer is the calibration board: the cameras' positions are worked out from the joints themselves, then scaled by the performer's height.
4. **Reconstruct.** Joints seen by at least two cameras are triangulated into 3D; short gaps are filled and the motion is smoothed.
5. **Export.** The skeleton is turned into joint rotations and saved as BVH, with JSON and CSV of the 3D joint positions.

## Features
- Projects, motions and recordings: upload videos, build a motion from 2 to 4 of them, pick the reference camera.
- Check videos before rendering: frame rate, length, lens data and where the clap or chirp was found.
- Render with live progress, cancel, compare versions and keep every version.
- Capture quality report: calibration error per camera, joints lost or flagged over time, and each camera's 2D view beside the 3D player.
- Export BVH, JSON and CSV.
- Playground: play a take on a sample or your own character (.glb, .gltf, .vrm, .fbx), in the browser.
- Streaming: live preview with the skeleton drawn on each camera, recording and a phone camera by QR code. It runs on a local computer for now, not on the hosted site.
- Accessibility settings: theme, text size, reduced motion, sound cues and keyboard shortcuts.

## Built with
Python (Django 5.2, Django REST framework), a Python pipeline (MediaPipe 1.1, RTMPose through rtmlib, OpenCV 5, aniposelib for triangulation and bundle adjustment), React 18 and TypeScript with three.js, PostgreSQL, nginx, gunicorn and uvicorn.

## Team
Lucas Beers, Cristhian Gutierrez-Cortes, Giancarlo Guevarra, Jeremiah Monteverde, Mark Narciso, Dzmitry Tsitou and Andrew Yang. Senior design project, Department of Computer Science, University of Nevada, Las Vegas (CS 472, fall 2026).

## Status
A working proof of concept. This repository is the record of the course project; development continues in a private repository.


## Installation Guide

### System Packages (Debian/Ubuntu)
```
debian@debian:~$ sudo apt install build-essential pkg-config
debian@debian:~$ sudo apt install python3-dev python3-venv
debian@debian:~$ sudo apt install libpq-dev          # PostgreSQL client/build libs (psycopg2)
debian@debian:~$ sudo apt install nginx
debian@debian:~$ sudo apt install python3-certbot-nginx libaugeas0
debian@debian:~$ sudo apt install postgresql         # PostgreSQL
debian@debian:~$ sudo apt install libegl1 libgles2 libgl1   # On Linux without a desktop, MediaPipe needs all three, or every render fails at "Detecting joints" (libGLESv2.so.2)
```

### System Packages (macOS)
Requires [Homebrew](https://brew.sh).
```
macos@macos:~$ brew install pkg-config
macos@macos:~$ brew install python@3.12
macos@macos:~$ brew install libpq          # PostgreSQL client/build libs (psycopg2)
macos@macos:~$ brew install nginx
macos@macos:~$ brew install certbot
macos@macos:~$ brew install postgresql@18  # PostgreSQL
```

### Certbot Setup (on the server)
```
debian@debian:~$ python3 -m venv /opt/certbot/
debian@debian:~$ /opt/certbot/bin/pip install --upgrade pip
debian@debian:~$ /opt/certbot/bin/pip install certbot
debian@debian:~$ ln -s /opt/certbot/bin/certbot /usr/bin/certbot
debian@debian:~$ certbot certonly --nginx
```

### Database Setup (PostgreSQL)
Current production database. Django connects with the `django.db.backends.postgresql` engine.
```
# Debian/Ubuntu
debian@debian:~$ sudo -u postgres psql
# macOS (Homebrew)
macos@macos:~$ psql postgres

postgres=# CREATE DATABASE db_name;
postgres=# CREATE USER username WITH PASSWORD 'password';
postgres=# GRANT ALL PRIVILEGES ON DATABASE db_name TO username;
postgres=# ALTER DATABASE db_name OWNER TO username;
postgres=# \c db_name
postgres=# GRANT ALL ON SCHEMA public TO username;
postgres=# \q
```
Note: you cannot `DROP DATABASE` while connected to it. Connect to another database first (`postgres` locally, `defaultdb` on DigitalOcean), then drop/create.

### .env
Make a copy from ./backend/.env_ and name it .env_dev
Adjust settings as per your setup

### Project Setup
```
debian@debian:~$ cd ./
debian@debian:~$ python3 -m venv ./backend/.venv
debian@debian:~$ source ./backend/.venv/bin/activate
(.venv) debian@debian:~$ pip install -r ./backend/requirements.txt
```

#### Migrate initial migrations
```
(.venv) debian@debian:~$ cd ./backend
(.venv) debian@debian:~$ python manage.py migrate
```

#### Create superuser
```
(.venv) debian@debian:~$ cd ./backend
(.venv) debian@debian:~$ python manage.py createsuperuser
```

## Local Development

### Running Development Servers

#### Backend Server
```
(.venv) debian@debian:~$ cd ./backend
(.venv) debian@debian:~$ python manage.py runserver
```

### Production App Server (gunicorn + uvicorn)
The production stack serves Django over ASGI with gunicorn managing uvicorn workers
(`motionboxpro/asgi.py` is the entrypoint). gunicorn and uvicorn are installed via `requirements.txt`.
```
(.venv) debian@debian:~$ gunicorn motionboxpro.asgi:application \
    -k uvicorn.workers.UvicornWorker \
    --bind unix:/run/motionboxpro.sock \
    --workers 3 --timeout 60
```
nginx reverse-proxies to that socket (`proxy_pass`).

#### Protected media on nginx
Recording videos go through Django's ownership check, then nginx sends the file. To turn this on, start the app with
`DJANGO_ENV=prod` (settings are then read from `backend/.env_prod`) and set `MEDIA_ACCEL_PREFIX=/protected_media`
in that file, matching the nginx location below. Left empty, as in development, Django sends the videos itself.
Do not set it in `.env_dev`: with no nginx in front, videos come back empty.

location /protected_media/ {
    internal;
    alias /absolute/path/to/backend/media/;   # must equal MEDIA_ROOT in Django settings
}

## Dedicated Server FAQ

#### Export a PostgreSQL database
`--clean --if-exists` makes the dump drop and recreate objects on import, so the target database does not need to be dropped first. Always single-quote the connection string (zsh treats `?` as a glob). On DigitalOcean append `?sslmode=require`.
```
debian@debian:~$ pg_dump 'postgresql://username:password@host:5432/database_name' --clean --if-exists --no-owner --no-privileges > data-dump.sql
```

#### Drop the public schema in a PostgreSQL database
```
debian@debian:~$ psql 'postgresql://username:password@host:5432/database_name' -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public;'
```

#### Import a PostgreSQL database
```
debian@debian:~$ psql 'postgresql://username:password@host:5432/database_name' < data-dump.sql
```

#### Restart services
```
(.venv) debian@debian:~$ sudo systemctl restart nginx
(.venv) debian@debian:~$ sudo systemctl restart postgresql
(.venv) debian@debian:~$ sudo systemctl restart motionboxpro        # gunicorn + uvicorn (app server)
```

## Contributing

### Development Workflow
1. Pull changes from `main`
```
debian@debian:~$ cd ./
debian@debian:~$ git switch main
debian@debian:~$ git pull
```
2. Create a new branch (see naming conventions below)
```
debian@debian:~$ git switch -c newbranch
```
3. Stage your files
```
debian@debian:~$ git add .
```
4. Create a commit
```
debian@debian:~$ git commit -m "message"
```
5. ONLY IF YOU WORKED ALONE IN YOUR BRANCH - Fetch changes
```
debian@debian:~$ git fetch origin
```
6. ONLY IF YOU WORKED ALONE IN YOUR BRANCH - Rebase against main - NEVER REBASE SHARED BRANCHES
```
debian@debian:~$ git rebase origin/main
```
7. Push your commit
```
debian@debian:~$ git push
```
8. On github - submit a pull request to `main`, request review from the team if needed

### Branch Strategy
- `main`: Main/development branch
- Features: `feature/feature-name`
- Bugs: `fix/bug-description`

### Code style
- Python: Follow PEP 8

#### Upgrading requirements.txt after installing/updating python package
```
(.venv) debian@debian:~$ cd ./backend
(.venv) debian@debian:~$ pip freeze > requirements.txt
```

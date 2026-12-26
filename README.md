# My Announcer

A web service that turns written announcements into speech for apartment complexes. Office staff type a message, and it is broadcast right away or at a set time.

Team project, Dec 2019 to Jan 2020.

## Features

- Text to speech with a male or female voice
- Emergency broadcasts that play as soon as they are saved
- Scheduled broadcasts with weekly or monthly repeats
- Spelling and spacing check, and a preview before saving
- Alarm sounds and custom intro and ending files
- Search by title or date
- Admin page showing who is online and daily visits

## Tech

- Spring Boot, Spring Data JPA, QueryDSL, Spring Security
- MySQL on AWS RDS
- Node.js and Socket.io for live user status
- Thymeleaf, jQuery
- Kakao and Naver TTS APIs, Saltlux text correction API

## Architecture

![architecture](https://user-images.githubusercontent.com/48176963/74619849-57da3680-517a-11ea-9cf5-65f08bccd887.JPG)

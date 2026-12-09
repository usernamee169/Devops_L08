# Devops_L08

П08. Docker compose- практика
Создать два стека:
1. Flask+redis– веб-приложение со счетчиком входов
2. Prometheus+grafana– сервер мониторинга

# 1. Собираем веб-приложение
(flask+redis)
Устанавливаем compose  
<img width="766" height="144" alt="Снимок" src="https://github.com/user-attachments/assets/3bbd12d0-e378-47af-9d52-95458f7839c8" />
<img width="624" height="140" alt="Снимок1" src="https://github.com/user-attachments/assets/cb758e6d-aaf2-4444-9efb-d051def62deb" />

Создаем каталог для проекта  
<img width="742" height="239" alt="Снимок2" src="https://github.com/user-attachments/assets/adb079d2-15da-47e0-a9c2-a95a962533c2" />

Создаем веб-приложение (app.py)  
<img width="781" height="376" alt="Снимок3" src="https://github.com/user-attachments/assets/d61df534-2192-4036-a074-22498c66e830" />

Объявляем зависимости для python  
Создаем dockerfile для контейнера с flask  
Создаем compose.yaml– описание 2х сервис-контейнеров  
<img width="567" height="571" alt="Снимок4" src="https://github.com/user-attachments/assets/e5dceef1-ec22-4d5f-bcf2-720a201e6186" />


Запускаем оба сервис-контейнера Flask+Redis  
<img width="541" height="171" alt="Снимок5" src="https://github.com/user-attachments/assets/1448b2a5-5143-4fab-8d9e-4461117c4181" />
<img width="495" height="203" alt="Снимок6" src="https://github.com/user-attachments/assets/2cccc86b-0743-4bcb-92b4-468f8ed90ad4" />

Проверка стека Flask+redis  
<img width="842" height="176" alt="Снимок7" src="https://github.com/user-attachments/assets/fa87fa15-0221-4828-b88f-ded177c72707" />
<img width="399" height="150" alt="Снимок8" src="https://github.com/user-attachments/assets/15d3884a-6591-4c18-9a7a-f5cd199a391d" />
<img width="467" height="181" alt="Снимок9" src="https://github.com/user-attachments/assets/9dd90a4f-5718-4ac2-bdea-058193e15c07" />


# 2. Собираем мониторинг (prometheus+grafana)  
Создаем каталог для проекта  
<img width="348" height="195" alt="Снимок10" src="https://github.com/user-attachments/assets/f85c5591-c8eb-4883-aedc-bece09f02eac" />

Создаемcompose.yamlдляPrometheus+Grafana  
Создаем конфиг для prometheus  
Создаем конфиг для grafana  
<img width="621" height="776" alt="Снимок11" src="https://github.com/user-attachments/assets/e20ab4b0-d63e-4982-bae4-48fdcb48ee40" />
<img width="495" height="342" alt="Снимок13" src="https://github.com/user-attachments/assets/173c9ba7-3581-4e84-b47a-a769dbb7455b" />
<img width="497" height="648" alt="Снимок12" src="https://github.com/user-attachments/assets/a90f60a4-5a2d-4c1f-a3b6-31dba7b5e6e6" />


Запускаем оба сервис-контейнера Prometheus+Grafana  
<img width="837" height="706" alt="Снимок14" src="https://github.com/user-attachments/assets/54f691f4-a448-43b4-a851-ce301ed1f8f8" />

Проверка мониторинга Prometheus+Grafana  
<img width="843" height="173" alt="Снимок15" src="https://github.com/user-attachments/assets/730d8f8c-5cdf-47c7-b172-5ed57dfe2fad" />
<img width="1449" height="850" alt="Снимок17" src="https://github.com/user-attachments/assets/71735f21-456a-4319-9427-555aa51d14ce" />

Добавляем мониторинг нашего Flask-приложения (и не только)  
Добавляем в compose.yaml описание нового контейнера– blackbox  

Пересобираем стек мониторинга  
Проверка экспортера  
<img width="1772" height="861" alt="Снимок21" src="https://github.com/user-attachments/assets/30faea69-c704-4e1f-9de3-42d474675a2a" />

Создаем дашборд  
<img width="1390" height="854" alt="Снимок20" src="https://github.com/user-attachments/assets/70226e1e-ac51-442c-b62b-8e12ddb8d9f8" />

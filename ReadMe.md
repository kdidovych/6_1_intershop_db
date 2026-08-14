# RESULTS FOR MENTOR
1. ER Diagram (DBeaver)
see "diagram.png" image file
<img src="./diagram.png" fullwidth="true" height="auto" display="block">
2. DB backup (dump)
see "kdidovych_6_1_intershop_db.sql"
code for db backup I was using (I am not created or used postgresql user or any other user myself. Used default provided):
```
pg_dump -h 127.0.0.1 -p 5432 -U postgres 6_1_intershop_db > kdidovych_6_1_intershop_db.sql
```


# REQUIREMENTS (TASK)
<a href="https://freshcode-training.kwiga.com/courses/javascript-developer-ru/prakticheskoe-zadanie-27">Link to kwiga</a>
<h1>📘 Практическое задание. 39. DB 01. Inter-shop DB</h1>
<section>
    <h2>DB. Inter-shop DB</h2>
    <p></p>
    <p>Необходимо создать базу данных интернет-магазина.<br><br>Бизнес сущности:<br>- товары,<br>- категории
        товаров,<br>- типы товаров,<br>- бренды товаров,<br>- модели товаров,<br>- склады,<br>- заказы,<br>- покупатели.<br><br>У
        товаров должен быть столбец - количество единиц каждого товара.<br><br>Необходимо создать связи между товарами.
        Связи могут быть разных типов:<br>- один ко многим,<br>- многие ко многим,<br>- и может быть один ко одному (а
        может и не быть).<br><br>Приблизительный макет базы данных - на рисунке в приложении.<br><br>Допускаются
        дополнительные сущности и обязательно нужны связующие таблицы для связей типа многие ко многим.<br><br>Задание
        сдавать в виде ссылки на репозиторий GitHub, в котором как минимум должен быть<br>скриншот ER диаграммы,
        выполненный в одной из программ (на выбор) DBeaver или DbVisualizer.</p>
    <p>DBeaver предпочтительнее.</p>
    <p>&nbsp;</p>
    <p><span style="font-size: 18px;"><em><strong>Приложение:</strong></em></span></p>
    <p></p>
    <p><img
            src="./task-requirements.png" width="100%"
            fullwidth="true" height="auto" display="block" data-file-id="4470652" data-original-src=""
            data-original-srcset="" justify="flex-start" hidemobile="false" allowzoom="false" allowdownload="false"
            hidetablet="false" hidedesktop="false"></p>
    <p></p>
    <p></p>
</section>


# INSTALLATION (Linux)
### POSTGRESQL
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql

sudo systemctl status postgresql
sudo -u postgres psql
ALTER USER postgres WITH PASSWORD 'your_new_secure_password';

### DBeaver
sudo snap install dbeaver-ce --classic


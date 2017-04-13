 - users
create table test.users(
id varchar(255) primary key,
username varchar(255),
password varchar(255));

 - comments

create table test.comments( 
board_no int not null,
board_queue int not null default 0, 
comments_no int not null auto_increment, 
content varchar(4000), 
user_name varchar(255), 
user_id varchar(255), 
primary key (comments_no)) default charset=utf8;

 - category

create table test.category(
name varchar(255) ,
id int primary key auto_increment)default charset=utf8;

 - board

CREATE TABLE board ( 
board_no int not null auto_increment, 
board_queue int not null default 0,
board_type int not null default 0,
title VARCHAR(100) NOT NULL, 
content VARCHAR(4000) NOT NULL, 
hit_cnt int NOT NULL, 
del_check VARCHAR(1) DEFAULT 'N' NOT NULL, 
reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL, 
reg_id VARCHAR(30) NOT NULL,
reg_username varchar(255),
category varchar(255),
primary key(board_no,board_queue)
);

*1. USER 생성*
<pre><code>show databases;
use —;

create database board_ci;
drop database board_ci;

create user 'board_php'@'localhost' identified by 'tiger';
drop user username [cascade : 삭제할 계정에 관련된 모든 스키마가 삭제];

GRANT ALL PRIVILEGES ON board_ci.* TO username@localhost;
REVOKE ALL PRIVILEGES ON board_ci.* FROM username@localhost;

flush privileges; </code></pre><br>

*2. board_ci 데이터베이스*
<pre><code>create database board_ci;</code></pre>
<br>

*2.1 Category 테이블*
<pre><code>create table category( -- 카테고리 테이블 
           category_id int primary key auto_increment, -- 카테고리번호
           category_name varchar(50), -- 카테고리명
           category_rank int -- 카테고리 순서
           );
</code></pre>
<br>

*2.2 Sub_Category 테이블*
<pre><code>create table Sub_Category( -- 서브 카테고리 테이블
           sub_category_id int primary key auto_increment, -- 서브 카테고리번호
           category_id int not null, -- 카테고리번호
           sub_category_name varchar(50),
           sub_category_rank int,
           foreign key(category_id) references category(category_id)
           );
</code></pre>
<br>

*2.3 Board 테이블*
<pre><code>create table board( -- 게시글 테이블
           board_id int primary key auto_increment, -- 게시글 번호
           title varchar(100), -- 제목
           description text, -- 본문
           author varchar(50), -- 작성자
           board_created datetime default current_timestamp, -- 게시글 작성일
           email varchar(20), -- 이메일
           password varchar(50) default 'N', -- 비밀번호
           sub_category_id int, -- 서브 카테고리번호
           tel varchar(15),
           secret varchar(1) default 'N',
           hits int(11) default 0
           foreign key(sub_category_id) references sub_Category(sub_category_id)
           );
</code></pre>
<br>

*2.4 Reply 테이블*
<pre><code>create table reply ( -- 댓글 테이블
           reply_id int primary key auto_increment,  -- 댓글 번호
           board_id int, -- 게시글 번호
           author varchar(50), -- 작성자
           description text, -- 댓글 본문
           reply_created datetime  default current_timestamp, -- 댓글 작성일
           foreign key(board_id) references board(board_id)
           );
</code></pre>

*2.5 Admin 테이블*
<pre><code>create table admin ( -- 어드민 테이블
           admin_id int primary key auto_increment,  -- 어드민 번호
           id varchar(50), -- 아이디
           password varchar(50), -- 패스워드
           name varchar(50), -- 이름
           email varchar(50), -- 이메일 
           tel varchar(50) -- 전화번호
           );
</code></pre>
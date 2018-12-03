
```
CREATE SCHEMA `gaesenak` DEFAULT CHARACTER SET utf8 ;


-- -----------------------------------------------------
-- table `gaesenak`.`user`
-- -----------------------------------------------------
CREATE TABLE `gaesenak`.`User` (
  `id_user` INT(11) NOT NULL,
  `email` VARCHAR(255) NOT NULL COMMENT '가입 이메일',
  `password` VARCHAR(20) NOT NULL COMMENT '비밀번호',
  `auth` VARCHAR(10) NOT NULL DEFAULT 'user' COMMENT '권한',
  `profile` VARCHAR(255) NULL COMMENT '프로필 사진',
  `nickname` VARCHAR(20) NOT NULL COMMENT '활동 닉네임',
  `phone` VARCHAR(11) NULL COMMENT '핸드폰 번호',
  `state` CHAR(1) NOT NULL DEFAULT 'Y' COMMENT '상태 ( Y : 정상, S : 활동중지, N : 탈퇴 )',
  `created` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '가입날짜',
  `updated` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '수정날짜',
  PRIMARY KEY (`id_user`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COMMENT = '회원 목록';
```
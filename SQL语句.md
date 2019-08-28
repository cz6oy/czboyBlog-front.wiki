### SQL语句
/*
Navicat MySQL Data Transfer

Source Server         : mysql
Source Server Version : 50726
Source Host           : localhost:3306
Source Database       : czboy

Target Server Type    : MYSQL
Target Server Version : 50726
File Encoding         : 65001

Date: 2019-08-28 23:08:22
*/

SET FOREIGN_KEY_CHECKS=0;

-- ----------------------------
-- Table structure for t_article
-- ----------------------------
DROP TABLE IF EXISTS `t_article`;
CREATE TABLE `t_article` (
  `id` varchar(100) NOT NULL COMMENT '主键ID',
  `title` varchar(20) DEFAULT NULL COMMENT '文章标题',
  `describe` varchar(20) DEFAULT NULL COMMENT '文章描述',
  `content` text COMMENT '文章内容',
  `create_time` date DEFAULT NULL COMMENT '创建时间',
  `hot_value` int(11) DEFAULT NULL COMMENT '热度',
  `visible` char(11) DEFAULT NULL COMMENT '是否对外可见',
  `star` int(11) DEFAULT NULL COMMENT '赞',
  `class_id` varchar(100) DEFAULT NULL COMMENT '分类',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for t_class
-- ----------------------------
DROP TABLE IF EXISTS `t_class`;
CREATE TABLE `t_class` (
  `id` varchar(100) NOT NULL,
  `class_name` varchar(20) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for t_user
-- ----------------------------
DROP TABLE IF EXISTS `t_user`;
CREATE TABLE `t_user` (
  `id` varchar(100) NOT NULL,
  `username` varchar(20) NOT NULL,
  `password` varchar(20) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

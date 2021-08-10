## 事务
	
	1.事务的基本介绍
		1.概念：
			* 如果一个包含多个步骤的业务操作，被事务管理，那么这些操作要么同时成功，要么同时失败。
		2.操作：
			1.开启事务：start transaction;
			2.回滚：rollback;
			3.提交：commit;
		3.演示：
			create table acount(
				id int primary key auto_increment,
				name varchar(10),
				balance double
			);
			-- 添加数据
			INSERT INTO acount VALUES(1, 'zhangsan', 1000.0),(2, 'lisi', 1000.0);

			select  * from acount ;

			update acount set balance = 1000;
			-- 张三给李四转账 500元
			-- 0.开启事务
			start transaction;
			-- 1.张三帐户 -500
			update acount set balance = balance - 500 where name = 'zhangsan';
			-- 2.李四帐户 +500
			-- 出错了...
			update acount set balance = balance + 500 where name = 'lisi';
			-- 发现执行没有问题，提交
			commit;
			-- 发现出问题了，回滚事务
			rollback;
		4.MYSQL数据库中事务默认自动提交
			
			* 事务提交的两种方式：
				* 自动提交：
					* mysql就是自动提交的
					* 一条DML（增删改）语句会自动提交一次事务。
				* 手动提交：
					* Oracle数据库默认是手动提交事务
					* 需要先开启事务，再提交
			* 修改事务的默认提交方式：
				* 查看事务的默认提交方式；select @@autocommit; -- 1代表自动提交 0代表手动提交
				* 修改默认提交方式：set @@autocommit = 0;
	2.事务的四大特征：
		1.原子性：是不可分割的最小操作单位，要么同时成功，要么同时失败。
		2.持久性：当事务提交或回滚后，数据库会持久的保存数据。
		3.隔离性：多个事务之间。相互独立。
		4.一致性：事务操作前后数据总量不变 
	3.事务的隔离级别（了解）
		* 概念：多个事务之间隔离的，相互独立的。但是如果多个事务操作同一批数据，则会引发一些问题，
				设置不同的隔离级别就可以解决这些问题。
		* 存在问题：
			1.脏读：一个事务，读取到另一个事务中没有提交的数据
			2.不可重复读（虚读）：在同一个事务中，两次读取到的数据不一样。
			3. 幻读：一个事务操作（DML）数据表中所有记录，另一个事务添加了一条数据，
					 则第一个事务查询不到自己的修改。
		* 隔离级别：
			1.read uncommitted：读未提交
				* 产生的问题：脏读、不可重复读、幻读 
			2.read committed;读已提交
				* 产生的问题：不可重复读、幻读
			3.repeatable read：可重复读
				* 产生的问题：幻读
			4.serializable：串行化
				* 可以解决所有问题
				
			* 注意：隔离级别从小到大安全性越来越高，但是效率越来越低
			* 数据库查询隔离级别：
				* select @@transaction_isolation;
			* 数据库设置隔离级别：
				* set global transaction isolation level 级别字符串;
		
		* 演示：
			set global transaction isolation level read uncommitted;
			start transaction;
			-- 转账操作
			update acount set balance = balance - 500 where id = 1;
			update acount set balance = balance + 500 where id = 2;
			!!! rollback;    回滚之后，数据变成更新之前的数据了。

			set global transaction isolation level read committed;
			start transaction;
			-- 转账操作
			update acount set balance = balance - 500 where id = 1;
			update acount set balance = balance + 500 where id = 2;
			commit;
			!!! commit执行前和执行后的数据查询结果不同。    
			
			set global transaction isolation level repeatable read;
			start transaction;
			-- 转账操作
			update acount set balance = balance - 500 where id = 1;
			update acount set balance = balance + 500 where id = 2;
			!!! 一个事务commit提交后，在另一个事务中多次查询的数据是一样的，
				   只有另一个事务也提交之后，查询的结果才是更新后的结果。
				   
			set global transaction isolation level serializable;
			start transaction;
			-- 转账操作
			update acount set balance = balance - 500 where id = 1;
			update acount set balance = balance + 500 where id = 2;
			commit;
			!!! 一个事务commit提交前，另一个事务查询不了数据，只有当前一个事务commit之后，
				才可以查到数据。

可变
	list
		可包含任意对象的有序集合
		通过下标索引（位置偏移）访问元素
		可变长度，异质，可任意嵌套
		支持原位改变
		对象应用数组
	通用操作
		改变某个元素值s[i]=x
			子主题 1
		改变特定范围内元素值
			s[i:j]=x
			s[i:j:k]=t
		删除元素
			del s[i]
			del s[i:j]
			del s[i:j:k]
		追加元素 s.append(x)
		扩展序列 s.extend(x)
		插入元素 s,insert(i,x)
不可变
通用操作
	判断元素是否存在序列之内
		x in s
		x not in s
	连接序列
		s1+s2
	重复元素
		s * n
	下标获取元素
		s[i]
	访问指定索引的范围
		s[i:j]
	按步长访问指定的索引范围
		s[i:j:k]
	获取序列长度
		len(s)
	获取最小值
		min(s)
	获取最大值
		max(s)
	统计总和
		sum(s)
	统计元素出现次数
		cities.index
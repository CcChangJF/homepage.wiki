#### 遍历数组
```shell
#method 1
for i in ${array[@]}
do
    echo $i
done

#method 2
for((i=0; i<${#array[@]};i++))
do
    echo ${array[$i]}
done
```
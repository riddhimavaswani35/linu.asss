 Q10: Input 10 numbers in an array and sort them in ascending order
echo "Enter 10 Numbers"
for((i=0;i<10;i++))
do
    read arr[$i]
done

for((i=0;i<10;i++))
do
    for((j=0;j<9-i;j++))
    do
        if [ ${arr[$j]} -gt ${arr[$((j+1))]} ]
        then
            temp=${arr[$j]}
            arr[$j]=${arr[$((j+1))]}
            arr[$((j+1))]=$temp
        fi
    done
done

echo "Sorted array in ascending order:"
echo "${arr[@]}"

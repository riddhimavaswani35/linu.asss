 Q9: Input a number and print its reverse
echo "Enter A Number"
read num
temp=$num
rev=0
while [ $num -gt 0 ]
do
    digit=$((num%10))
    rev=$((rev*10+digit))
    num=$((num/10))
done
echo "Reverse of $temp is $rev"

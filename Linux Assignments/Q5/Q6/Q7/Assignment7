 Q7: Accept an operator and two numbers and display the result
echo "Enter First Number"
read a
echo "Enter Second Number"
read b
echo "Enter Operator (+,-,/,*)"
read op

case $op in
    +)
        result=$((a+b))
        ;;
    -)
        result=$((a-b))
        ;;
    /)
        if [ $b -eq 0 ]
        then
            echo "Cannot divide by zero"
            exit 1
        fi
        result=$((a/b))
        ;;
    \*)
        result=$((a*b))
        ;;
    *)
        echo "Invalid Operator"
        exit 1
        ;;
esac
echo "Result for ($op) is $result"

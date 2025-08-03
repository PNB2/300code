# 300code
300baicode.com
#twoSum example nums = [2, 7, 11, 15], target = 9
hint1: A really brute force way would be to search for all possible pairs of numbers but that would be too slow. Again, it's best to try out brute force solutions for just for completeness. It is from these brute force solutions that you can come up with optimizations.
hint2:So, if we fix one of the numbers, say x, we have to scan the entire array to find the next number y which is value - x where value is the input parameter. Can we change our array somehow so that this search becomes faster?
hint3:The second train of thought is, without changing the array, can we use additional space somehow? Like maybe a hash map to speed up the search?
init map -> i=0 nums[0] = 2
Calculate the Complement: y = 9 - 2 = 7. so we don't have key 7
the current number nums[i] ->2 and its index i -> 0 are added to the map using map.set(nums[i], i) --> map.set(2,0)
next loop i = 1 --> nums[1] = 7 -> y = 9 - 7 = 2 => the map has 2->it means we have found the two numbers that sum up to the target
The function then returns an array containing the index of the complement (map.get(y)) -->0  and the current index (i)-> 1 ==> the result: [0,1]

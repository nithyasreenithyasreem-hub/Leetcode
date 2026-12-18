# Leetcode

1. Jewels and Stones
Count how many stones are also jewel types.
Sample input: jewels = &quot;aA&quot;, stones = &quot;aAAbbbb&quot;
Output: 3

class Solution:
    def numJewelsInStones(self, jewels, stones):
        count = 0
        for i in stones:
            if i in jewels:
                count += 1
        return count

2. Contains Duplicate
Return True if any value appears more than once.
Sample input: [1,2,3,1]
Output: True

class Solution:
    def containsDuplicate(self, nums):
        return len(nums) != len(set(nums))

3. Intersection of Two Arrays
Return the unique values present in both lists.
Sample input: [1,2,2,1], [2,2]
Output: [2]

class Solution:
    def intersection(self, nums1, nums2):
        a = set(nums1)
        b = set(nums2)
        c = a.intersection(b)
        return list(c)


  4.Check if the Sentence Is Pangram
  Check whether a sentence uses every English letter.
  Sample input: &quot;thequickbrownfoxjumpsoverthelazydog&quot;
  Output: True
  class Solution:
    def checkIfPangram(self, sentence):
        s = set(sentence)
        if len(s.intersection("abcdefghijklmnopqrstuvwxyz")) == 26:
            return True
        else:
            return False

    5. Single Number
    
    Every number appears twice except one. Find that one.
    Sample input: [4,1,2,1,2]
    Output: 4

    class Solution:
    def singleNumber(self, nums):
        for i in nums:
            if nums.count(i) == 1:
                return i

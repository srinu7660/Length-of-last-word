# Length-of-last-word
class Solution(object):     def lengthOfLastWord(self, s):         # Strip trailing spaces and split by spaces         words = s.strip().split()         # Return the length of the last word         return len(words[-1]

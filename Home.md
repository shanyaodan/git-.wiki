

try a git gc? – hjpotter92 Aug 20 '16 at 20:19
@hjpotter92 I ran it. Can you check my edit? – Jake Miller Aug 20 '16 at 22:11
Try git fsck --full now. Also go through stackoverflow.com/a/20264177/1190388 – hjpotter92 Aug 20 '16 at 22:17
1
may be you have lost the HEAD. Recreate it using echo ref: refs/heads/master >.git/HEAD – Rohan Khude Aug 21 '16 at 18:02
or use git symbolic-ref HEAD refs/heads/master for newer version of github – Rohan Khude
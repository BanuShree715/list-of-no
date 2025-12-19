# list-of-no
L=[2,13,15,28,25,51,55,5,7]
n=int(input("enter the number to be searcher :"))
found=0
for x in L:
    if x==n:
        print("item found at position :",L.index(n)+1)
        found=1
    if found==0:
            print("item not found")

OUTPUT

[2, 5, 3, 15, 13, 28, 21, 55, 7, 9]
the minimum elements is : 2
index of minimum element is : 0

'''program to rotate a 2d matrix with 90 degree clockwise direction'''
n=int(input("enter size:"))
matrix=[]
for i in range(n):
    row=list(map(int,input().split()))
    matrix.append(row)

print("90 degree rotate:")
for i in range(n):
    for j in range(n-1,-1,-1):
        print(matrix[j][i], end=" ")
    print()

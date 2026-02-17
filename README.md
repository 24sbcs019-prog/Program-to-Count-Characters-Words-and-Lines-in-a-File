# Program-to-Count-Characters-Words-and-Lines-in-a-File
k = open('a.txt', 'r')

char = 0
wc = 0
lc = 0

for line in k:
    lc += 1
    wc += len(line.split())
    char += len(line)

print("The no.of chars is", char)
print("The no.of words is", wc)
print("The no.of lines is", lc)
output:
The no.of chars is 120
The no.of words is 20
The no.of lines is 5

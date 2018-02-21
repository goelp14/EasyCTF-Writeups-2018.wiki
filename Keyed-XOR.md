## Keyed XOR

This problem was one that I truly used team work on. My teammate was the first one to take a look at this one and set up:

```from binascii import unhexlify
from binascii import hexlify

x = []
for i in '	 \
	 \
				 \
		 \
	 \
	':
	  x.append(ord(i))
i = 0
while i < 20538:
	key = 'superhuman'
	flag = ''
	for i in range(len(x)):
		flag += chr(x[i] ^ ord(key[i % len(key)]))
	print("\n" + flag)
	i += 1
```

This gave us **easyctf{** but nothing else. While looking at this code I was thinking, "Whats with all those spaces?" After asking my teammate he told me that this is what was printed when he opened the file. This struck me as odd because I know the XOR format is like **\x<hex>**. That means that our text editor is not able to view the characters. So, I wrote another program to work on this. 


TO BE CONTINUED
Installing on Windows：

1）Install by using binary file：
	
        1）download the binary file from http://
        2）decompress the file " spectrum.zip " and and extract it to "c:\Users\xxx"
        3）start the cmd window
        4）run the program
		c:\Users\xxx> geth --testnet console

2）Install by using source code

	1）First of all, you need to install a package management software for Windows named "chocolatey". Please refer to https://chocolatey.org for Installation method.
	2）Install git, golang, mingw by using chocolatey
		c:\Users\xxx> choco install git
		c:\Users\xxx> cholo install golang 
		c:\Users\xxx> cholo install mingw

	3）Set environment variables {GOPATH} of golang：
		c:\Users\xxx> mkdir {GOPATH}
		c:\Users\xxx> set "GOPATH={GOPATH}"
		c:\Users\xxx> set "Path={GOPATH}\bin;%Path%"
	4）download the source on the git： 
		c:\Users\xxx> cd {GOPATH}
		{GOPATH}> mkdir src\github.com\SmartMeshFoundation\
		{GOPATH}> cd src\github.com\SmartMeshFoundation\
		...\SmartMeshFoundation> git clone https://github.com/SmartMeshFoundation/Spectrum.git
	5）compile source code：
		...\SmartMeshFoundation> cd Spectrum
		...\SmartMeshFoundation> go install -v ./cmd/...
	6）run the program：
		c:\Users\xxx> geth --testnet console

#beispielprogramm für data.txt, plot_data.py und python plot_data.py

all: build/plot.pdf build/parameter.txt
	mkdir -p build
build/plot.pdf: L.txt lambda.txt I.txt | build
	python auswertung.py

build/parameter.txt: L.txt lambda.txt I.txt | build
	python auswertung.py

clean:
	rm -rf build

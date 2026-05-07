TEX=pres.tex
PDF=pres.pdf
MAIN=pres

LATEX=latexmk
LATEXFLAGS=-lualatex -shell-escape -interaction=nonstopmode

all: $(PDF)

$(PDF): $(TEX)
	lualatex $(TEX)
	biber $(MAIN)
	lualatex $(TEX)
	lualatex $(TEX)

clean:
	$(LATEX) -c

fclean: clean
	rm -f $(PDF)

re: fclean all

watch:
	latexmk -lualatex -shell-escape -pvc $(TEX)

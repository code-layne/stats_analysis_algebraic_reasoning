# unit03/midyear/Makefile — build the cumulative mid-year exam (Lessons 1.0–3.2), both forms.
#
# Self-contained, on the finals/ model (LESSON_SHAPE.md section 6): the mid-year exam is a
# STANDALONE deliverable merged into no packet, so it is NOT added to shared/unit.mk or
# shared/root.mk and it cannot reflow the pagination of unit 3's verified student/key packets.
# Every subdirectory holding a main.tex compiles to target/<unit>/midyear/<name>/main.pdf.

PROJECT_ROOT := $(abspath ../..)
UNIT         := $(notdir $(abspath ..))
TEXINPUTS    := $(PROJECT_ROOT)/shared//:$(PROJECT_ROOT)/math-shared:
PDF_DIR      := $(PROJECT_ROOT)/target/$(UNIT)/midyear
LATEXFLAGS   := -xelatex -interaction=nonstopmode -halt-on-error -file-line-error

EXAMS := $(patsubst %/main.tex,%,$(wildcard */main.tex))

.PHONY: all clean $(EXAMS)
all: $(EXAMS)
$(EXAMS):
	@mkdir -p $(PDF_DIR)/$@
	cd $@ && TEXINPUTS="$(TEXINPUTS)" latexmk $(LATEXFLAGS) -outdir="$(PDF_DIR)/$@" main.tex
	@echo "OK  $(UNIT) mid-year exam -> target/$(UNIT)/midyear/$@/main.pdf"

clean:
	rm -rf $(PDF_DIR)

# Grading: `make manifest COMP=<name>` and `make roster-packets COMP=<name> ROSTER=<path>`
# run shared/unit.mk's grading targets for midyear/<name>. See shared/unit.mk.
# ROSTER may start with ~/ and may be relative to this directory.
.PHONY: manifest roster-packets
manifest roster-packets:
	@$(MAKE) --no-print-directory -C .. $@ COMP=$(notdir $(CURDIR))/$(patsubst %_key,%,$(COMP)) \
	    $(if $(ROSTER),ROSTER="$(abspath $(patsubst ~/%,$(HOME)/%,$(ROSTER)))")

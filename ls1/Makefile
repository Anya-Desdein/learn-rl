VENV := .venv
PYTHON := $(VENV)/bin/python
PIP := $(VENV)/bin/pip
SCRIPT := ver0

# Default target when you just type `make`
.DEFAULT_GOAL := run

# 1. Create virtual environment and install dependencies
setup: $(VENV)/bin/activate

$(VENV)/bin/activate:
	python3 -m venv $(VENV)
	$(PIP) install --upgrade pip
	$(PIP) install torch numpy matplotlib

# Lightweight CPU-only setup (optional: run `make setup-cpu`)
setup-cpu:
	python3 -m venv $(VENV)
	$(PIP) install --upgrade pip
	$(PIP) install torch --index-url https://pytorch.org
	$(PIP) install numpy matplotlib

# 2. Run the script (automatically runs setup first if .venv doesn't exist)
run: setup
	$(PYTHON) $(SCRIPT)

# 3. Clean up the virtual environment and generated plots
clean:
	rm -rf $(VENV) *.png __pycache__

.PHONY: setup setup-cpu run clean
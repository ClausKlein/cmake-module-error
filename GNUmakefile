# Standard stuff

.SUFFIXES:
$(VERBOSE).SILENT:

MAKEFLAGS+= --no-builtin-rules          # Disable the built-in implicit rules.
MAKEFLAGS+= --warn-undefined-variables  # Warn when an undefined variable is referenced.

UNAME:=$(shell uname)
ifeq (${UNAME},Darwin)
  CXX=g++-16
  CC=gcc-16
  CXXFLAGS=-stdlib=libstdc++
  LDFLAGS=-stdlib=libstdc++
endif

CXXFLAGS=-Wall -Wextra -Wpedantic -Wunused -Wshadow
CPPFLAGS=-I/usr/local/include

.PHONY: all clean distclean working headeronly failing format docker-build docker-run

all: working headeronly

working:
	cmake --version
	cd module-lib && cmake --preset default -Wno-author --trace-expand --trace-source=helpers.cmake --log-level=VERBOSE \
		&& cmake --build --preset default --target install
	cd module-exe && cmake --preset default -Wno-author --fresh --log-level=VERBOSE && cmake --build --preset default --target test

failing:
	TEST_FORCING_MODULE_ERROR=ON $(MAKE) working
	#XXX -run-clang-tidy -p build/module-exe

headeronly:
	cmake --version
	cd header-lib && cmake --preset default --fresh --log-level=VERBOSE && cmake --build --preset default --target install
	cd header-exe && cmake --preset default -Wno-author --fresh --log-level=VERBOSE && cmake --build --preset default --target test
	#XXX -run-clang-tidy -p build/header-lib

docker-run:
	docker run -it -v ${PWD}:/home/workdir setup-cpp-ubuntu

docker-build:
	docker build -f .devcontainer/Dockerfile -t setup-cpp-ubuntu .

clean:
	rm -rf build stagedir

distclean:
	git clean -xdf

format:
	git clang-format main
	#XXX git ls-files ::*CMakeLists.txt ::*.cmake | xargs gersemi -i

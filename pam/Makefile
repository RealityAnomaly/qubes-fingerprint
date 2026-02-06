ROOT_DIR ?= $(shell git rev-parse --show-toplevel)
RPMS_DIR := $(ROOT_DIR)/build/rpms
INSTALL_DIR ?= /

SPEC_IN := package.spec
FILES_IN := $(shell find $(CURDIR) -type f)
SRC_FILES_IN := $(shell find $(CURDIR) -type f -name "*.py")

ARCH := $(shell arch)
NAME := $(shell rpm -q --qf "%{NAME}\n" --specfile $(SPEC_IN) | head -n1)
VERSION := $(shell rpm -q --qf "%{VERSION}\n" --specfile $(SPEC_IN) | head -n1)
RELEASE := $(shell rpm -q --qf "%{RELEASE}\n" --specfile $(SPEC_IN) | head -n1)

RPMS_OUT := $(RPMS_DIR)/$(ARCH)/$(NAME)*-$(VERSION)-$(RELEASE).$(ARCH).rpm
SIGNING_KEY := isa-signing-temp@mid.glassway.net

all: $(RPMS_OUT)

$(RPMS_OUT): $(FILES_IN)
	@echo "==> Rebuilding RPM for component $(NAME)"
	@rpmbuild --quiet --define "_rpmdir $(RPMS_DIR)" --build-in-place -ba $(SPEC_IN)
	@rpmsign --addsign --key-id $(SIGNING_KEY) $(RPMS_OUT)
	@touch $@

.PHONY: check

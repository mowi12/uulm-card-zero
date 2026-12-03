# Host-side unit tests for the platform independent modules.
# Usage: make -C tests

ROOT := ..
BUILD := build

CFLAGS += -std=c11 -Wall -Wextra -Werror -pedantic -g -I$(ROOT) -I.
CFLAGS += -fsanitize=address,undefined

MODULE_SOURCES := $(wildcard $(ROOT)/desfire/*.c) $(wildcard $(ROOT)/card/*.c)
TEST_SOURCES := $(wildcard *.c)

.PHONY: test clean

test: $(BUILD)/run_tests
	./$(BUILD)/run_tests

$(BUILD)/run_tests: $(MODULE_SOURCES) $(TEST_SOURCES) $(wildcard $(ROOT)/*/*.h) $(wildcard *.h)
	@mkdir -p $(BUILD)
	$(CC) $(CFLAGS) -o $@ $(MODULE_SOURCES) $(TEST_SOURCES)

clean:
	rm -rf $(BUILD)
